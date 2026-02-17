# Scaling LLM Systems

> This is not about training. It's about everything that happens after you have a model and need to serve it to real users at real load.

---

## The Core Tension

LLM inference has an unusual cost structure compared to traditional web services:

- **Compute is memory-bound**, not compute-bound. Throughput is limited by GPU memory bandwidth, not FLOPs.
- **Requests are not uniform.** A 10-token completion and a 4,000-token completion can differ by 100x in latency and cost, yet they arrive in the same queue.
- **State is large.** The KV cache for a long context can be gigabytes per request, making request routing and memory management first-class concerns.

This changes almost every scaling intuition you have from traditional services.

---

## Latency vs Throughput: Know Which One You're Optimizing

These are genuinely in tension at the infrastructure level.

**Throughput optimization** means batching requests together. The GPU processes tokens for multiple requests in parallel, amortizing the memory bandwidth cost. More batching = better GPU utilization = lower cost per request. But it introduces queuing delay and increases tail latency.

**Latency optimization** means minimizing time-to-first-token (TTFT) and time-per-output-token (TPOT). This often requires reserving capacity, running smaller batches, and accepting worse GPU utilization.

The right tradeoff depends on your use case:

| Use Case | Priority | What to Optimize |
|----------|----------|-----------------|
| Chat / interactive | Latency | TTFT < 500ms, TPOT < 50ms |
| Document summarization | Throughput | tokens/sec/dollar |
| Batch classification | Throughput | requests/hour |
| Real-time voice | Extreme latency | TTFT < 200ms |
| Async pipelines | Throughput | queue depth management |

**Mistake:** Treating all LLM requests the same. A summarization job running in the background does not need the same SLA as a user typing in a chat box.

---

## Horizontal Scaling

### Stateless Replicas

The basic pattern: run multiple inference servers behind a load balancer. Each replica is stateless — it doesn't store KV cache between requests.

This works well for short-context use cases. The problem emerges with long contexts or multi-turn conversations:

- A conversation's KV cache lives on one replica. Routing subsequent turns to a different replica means recomputing the entire context from scratch (expensive) or transferring the KV cache (complex).
- **Session affinity** (sticky routing) solves this but creates hot spots when some users are more active than others.

### Prefix Caching

If many requests share a long common prefix (a system prompt, a retrieved document, a tool schema), you can cache the KV activations for that prefix across requests.

Most inference frameworks (vLLM, TGI, TensorRT-LLM) support this. The win can be enormous: a 2,000-token system prompt reused across 1,000 requests saves 2M tokens of compute.

**Design implications:**
- Put stable content (instructions, personas, tool schemas) at the beginning of the prompt, before dynamic content.
- Prefix caching only works if the prefix is byte-identical. Even a single character difference invalidates the cache.
- Cache hit rate should be a first-class metric.

### Disaggregated Prefill/Decode

This is the pattern that serious inference infrastructure teams are moving toward.

Prefill (processing the input prompt) and decode (generating output tokens autoregressively) have very different compute profiles:

- **Prefill** is compute-bound. It processes all input tokens in parallel. Throughput-optimized GPUs (H100 SXM) are best.
- **Decode** is memory-bandwidth-bound. It generates one token at a time, repeatedly reading the full model weights. Latency-optimized GPUs or even CPUs+KV offload can work.

By running these on separate hardware pools and routing accordingly, you can optimize each phase independently.

**When this matters:** At high load, head-of-line blocking happens when long prompts monopolize the prefill stage, starving decode. Disaggregation lets you scale each independently.

---

## Vertical Scaling

### Model Parallelism

Single models that exceed GPU memory require parallelism:

**Tensor parallelism (TP):** Splits individual weight matrices across GPUs. All-reduce communication on every layer. Best within a single node (NVLink). Communication overhead grows with TP degree.

**Pipeline parallelism (PP):** Assigns different layers to different GPUs. Introduces pipeline bubbles (idle time between micro-batches). Better across nodes than TP, but harder to load balance.

**Sequence parallelism:** Distributes the sequence dimension (useful for very long contexts). Works alongside TP.

For serving (not training), the practical guidance:
- Stay within a single node with TP if possible (NVLink bandwidth vs PCIe bandwidth is a 10x difference).
- Use PP only when the model doesn't fit on one node.
- TP degree of 4–8 is typically the sweet spot before communication overhead dominates.

### Quantization

Reducing weight precision reduces memory footprint and can increase throughput:

| Precision | Memory | Throughput | Quality |
|-----------|--------|------------|---------|
| FP16 / BF16 | Baseline | Baseline | Baseline |
| INT8 (W8A16) | ~0.5x | ~1.2–1.5x | Near-lossless for most tasks |
| INT4 (GPTQ, AWQ) | ~0.25x | ~1.5–2x | Small quality loss, task-dependent |
| FP8 (H100 native) | ~0.5x | ~1.5–2x | Near-lossless |

**Practical advice:**
- INT8 is almost always safe to deploy. Start there.
- INT4 requires evaluation on your specific task distribution before shipping.
- Quantization affects long-form generation and reasoning more than short classification tasks.
- Activations are harder to quantize than weights. W8A16 (quantized weights, float activations) is safer than W8A8.

---

## Request Scheduling

The scheduler is one of the highest-leverage components in an inference system.

### Continuous Batching

Traditional batching waits for a fixed number of requests before sending them together. This is simple but creates head-of-line blocking: a slow request delays everyone.

**Continuous batching** (iteration-level scheduling): requests join and leave the batch at token boundaries. A request that completes early frees its slot for a new request immediately, without waiting for the whole batch.

vLLM popularized this. If you're building your own serving layer, this is table stakes.

### Preemption and Priority

When the system is overloaded, you need a preemption policy:

- **FIFO** is simple but lets long requests monopolize resources.
- **Shortest-job-first** (based on predicted output length) maximizes throughput but is unfair to long requests.
- **Priority queues** for different request classes (interactive vs batch) are common in production.

**Output length prediction** is harder than it sounds. Models don't announce how long their response will be. Options:
- Use a small classifier to predict short/medium/long.
- Use the `max_tokens` parameter as a proxy (users who set low limits tend to get short responses).
- Let the scheduler adapt dynamically based on observed token rates.

### Memory Management (PagedAttention)

The KV cache for a request must be allocated in advance, but you don't know the final sequence length until generation ends. Over-allocation wastes memory; under-allocation causes out-of-memory errors.

**PagedAttention** (the core innovation of vLLM) manages KV cache like virtual memory pages — allocating blocks on demand and allowing non-contiguous physical storage. This dramatically improves memory utilization and enables larger effective batch sizes.

If you're using vLLM or a derivative, this is handled for you. If you're building custom serving, this is the hard problem.

---

## Caching Strategies

### Semantic Caching

For identical prompts, you can cache the output. But identical prompts are rare. Semantic caching matches approximate prompts:

1. Embed the incoming prompt.
2. Search a vector store for similar prompts.
3. If similarity > threshold, return the cached response.

**When this works:** FAQ bots, customer support, anything with a finite distribution of questions.

**When this fails:**
- Similarity threshold is hard to tune. Too aggressive and you return wrong cached answers. Too conservative and cache hit rate is low.
- Cached answers go stale. You need TTL and invalidation logic.
- For creative or personalized tasks, caching semantic equivalents is actively wrong.

**Measure:** Cache hit rate, staleness rate, user satisfaction on cache hits vs misses.

### KV Cache Offloading

When a long conversation's KV cache doesn't fit in GPU memory, you can offload it to CPU RAM or NVMe and load it back on demand. This trades latency for increased context capacity.

CPU offload adds ~1–5ms per layer load. For long pauses between conversation turns (user thinking for 30 seconds), this is invisible. For rapid back-and-forth, it's noticeable.

---

## Autoscaling

LLM inference doesn't autoscale the same way web services do. The key difference: **GPU instances take minutes to spin up**, not seconds. You need to be ahead of demand.

### Scale-out Triggers

Standard CPU/memory utilization metrics don't work well. Better signals:

- **Queue depth:** Number of requests waiting for a GPU slot.
- **Time-in-queue p95:** If requests are waiting more than Xms, scale out.
- **GPU memory utilization:** Proxy for batch occupancy.
- **KV cache utilization:** When this hits ~80%, you're close to OOM under burst.

### Warm Pools

Keep a pool of pre-warmed instances that have loaded model weights. Warm instances can serve in seconds; cold instances take minutes to load a 70B model.

Cost: warm pool instances are idle but cost money. Size the warm pool based on burst prediction (time-of-day patterns, event-driven spikes).

### Spot/Preemptible Instances

LLM inference can run on preemptible instances for batch workloads (summarization, classification) but not for interactive use cases. Design async pipelines to checkpoint and retry on preemption.

---

## Common Failure Modes at Scale

**KV cache thrashing:** Under high load, the scheduler evicts KV cache pages to make room for new requests. Evicted requests must either abort or recompute from scratch. Monitor eviction rate as a leading indicator of overload.

**Prefill starvation:** Decode-heavy workloads (lots of long outputs) can starve incoming prefill requests, causing time-to-first-token to spike. Disaggregated prefill/decode addresses this, but so does simple priority schemes that reserve capacity for prefill.

**Model loading race conditions:** Multiple replicas loading the same model weights simultaneously can saturate your model storage bandwidth. Stagger instance startups or use a model cache service.

**Thundering herd on autoscale:** When a burst of traffic triggers autoscaling, the new instances aren't ready for minutes. The existing instances absorb the spike; their queues grow; latency degrades. Mitigate with predictive scaling (scale before the spike) and circuit breakers.

**OOM from unexpected long outputs:** A model generating 50,000 tokens when you expected 500 can OOM your inference server. Always set hard `max_tokens` limits at the infrastructure level, not just the application level.

---

## Quick Reference: Scaling Decision Tree

```
Is latency more important than cost?
├── Yes → Minimize batch size, use dedicated instances, no spot
└── No → Maximize batching, use spot/preemptible, async queues

Are many requests sharing a long common prefix?
├── Yes → Enable prefix caching, put shared content first in prompt
└── No → Skip prefix caching complexity

Does your model fit on one GPU?
├── Yes → Single-GPU serving, max batch size
└── No → Tensor parallelism first, pipeline parallelism if cross-node

Do you have long multi-turn conversations?
├── Yes → Session affinity, KV cache offloading, persistent cache
└── No → Stateless replicas, simple load balancing

Is your workload bursty?
├── Yes → Warm pool + predictive autoscaling + queue depth triggers
└── No → Fixed capacity, optimize for steady-state utilization
```
