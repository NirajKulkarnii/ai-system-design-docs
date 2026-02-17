# LLM Observability

> Traditional APM tools tell you your service is "healthy" while your LLM outputs are quietly degrading. LLM observability requires a different set of signals, a different mental model, and new tooling.

---

## Why LLM Observability is Different

A traditional service is observable if you can see its inputs, outputs, latency, and error rate. For LLMs, this is necessary but not sufficient:

- **Outputs can degrade without "errors."** The model returns HTTP 200 and a grammatically correct response, but the response is factually wrong, off-topic, or violates policy. Standard error rate monitoring misses this entirely.
- **Behavior is stochastic.** The same input can produce different outputs. Observability must account for distribution, not just individual samples.
- **The root cause is often the prompt, not the code.** A subtle prompt change or a model version update can degrade quality system-wide without any code error. You need to know when behavior shifts.
- **Costs are tied to behavior.** A model that learns to generate verbose responses will cost more over time, even if latency and error rates are unchanged.

---

## The Four Pillars of LLM Observability

### 1. Trace Everything

Every LLM request should be associated with a full trace that captures:

```json
{
  "trace_id": "tr_01HX...",
  "session_id": "ses_...",
  "user_id": "usr_...",
  "timestamp": "2026-02-17T14:23:11.234Z",
  "feature": "chat",
  "model": "claude-sonnet-4-5",
  "prompt_version": "customer_support_v2.3",
  
  "input": {
    "messages": [...],
    "system_prompt_hash": "a1b2c3d4",
    "context_injected": true,
    "rag_chunks_count": 3,
    "prompt_tokens": 1247,
    "cache_read_tokens": 800
  },
  
  "output": {
    "completion_tokens": 312,
    "stop_reason": "end_turn",
    "latency_ms": 1823,
    "ttft_ms": 342,
    "response_hash": "e5f6..."
  },
  
  "cost": {
    "input_cost_usd": 0.00149,
    "output_cost_usd": 0.00156,
    "total_usd": 0.00305
  },
  
  "quality": {
    "guardrail_pass": true,
    "format_valid": true,
    "llm_judge_score": null  // Sampled async, not per-request
  },
  
  "metadata": {
    "retry_count": 0,
    "cache_hit": true,
    "ab_experiment_id": "exp_promptv3_test"
  }
}
```

Don't log the full prompt and response to your primary metrics store — it's too large and too sensitive. Log hashes for deduplication and sampling keys, and store full payloads in a separate, access-controlled log store.

### 2. Metrics That Actually Matter

**Operational metrics (standard):**
- Latency: P50, P95, P99 — broken down by feature, model, prompt version
- Error rate: HTTP errors, timeout rate, model refusal rate
- Throughput: requests/second, tokens/second

**Quality metrics (LLM-specific):**
- LLM judge score: sample 1–5% of traffic, run async quality evaluation
- Format validity rate: % of responses passing schema validation
- Faithfulness rate (for RAG): % of responses grounded in retrieved context
- Refusal rate: broken into "appropriate refusals" vs. "false refusals" (requires labeling)

**Cost metrics:**
- Cost per request (P50, P95)
- Cost per user (daily, monthly)
- Cost by feature
- Cache hit rate (with cost delta)
- Cost vs. traffic ratio (should be stable; a ratio increase signals quality regression)

**Behavior metrics (new for LLM):**
- Response length distribution: median and P95 output token count
- Tool call rate (for agents): how often the model calls tools, and which tools
- Regeneration rate: users requesting a new response (proxy for dissatisfaction)

### 3. Distributed Tracing for Multi-Step Pipelines

For pipelines with multiple LLM calls (chains, RAG, agents), standard tracing isn't enough. You need LLM-aware distributed tracing:

```
Trace ID: tr_01HX...
│
├── Span: input_guardrail (12ms)
│
├── Span: retrieval (143ms)
│   ├── embed_query (23ms)
│   ├── vector_search (89ms) [top_k=50]
│   └── reranker (31ms) [top_k=5]
│
├── Span: llm_call (1823ms)
│   ├── tokens_in: 1247
│   ├── tokens_out: 312
│   └── cache_hit: true
│
└── Span: output_guardrail (45ms)
```

This lets you see:
- Which step is the latency bottleneck
- How retrieval quality (chunk scores) correlates with output quality
- Whether guardrail latency is growing over time
- Where errors originate in a complex pipeline

Tools like LangSmith, Langfuse, Arize, and OpenLLMetry provide LLM-aware tracing. At a minimum, instrument your own spans and export to your existing tracing infrastructure (Datadog, Honeycomb, Jaeger).

### 4. Quality Monitoring (Not Just Error Monitoring)

Quality monitoring is the hardest part and the most commonly skipped.

**Async LLM judge pipeline:**

```
Production Traffic
        │
        │ Sample 2-5%
        ▼
[Quality Evaluation Queue]
        │
        ▼
[LLM Judge] (async, non-blocking)
        │
        ▼
[Quality Metrics Store]
        │
        ▼
[Dashboard + Alerts]
```

Running quality evaluation on every request adds too much latency and cost. Sample instead. A 2% sample at 1M req/day gives you 20,000 quality evaluations daily — more than enough statistical power.

**What the LLM judge evaluates:**
- Accuracy / factual correctness
- Helpfulness / task completion
- Policy compliance
- Tone and style appropriateness

Combine with human review of flagged samples (score < threshold) for calibration.

---

## What to Alert On

### Page-Level Alerts (Immediate Response Required)

| Alert | Threshold | Why |
|-------|-----------|-----|
| Inference error rate | > 5% for > 5 minutes | System failure |
| P95 latency | > 3x baseline for > 10 minutes | Infrastructure problem |
| LLM API error rate | > 1% | Provider issue |
| Cost per hour | > 3x baseline | Runaway requests or bug |
| Agent iteration limit hit rate | > 10% | Agent stuck in loop |

### Warning-Level Alerts (Next Business Day)

| Alert | Threshold | Why |
|-------|-----------|-----|
| Quality score (LLM judge) | < 0.75 (7-day moving avg) | Quality regression |
| False refusal rate | > 3% (7-day moving avg) | Guardrails too aggressive |
| Format validity rate | < 95% | Prompt or model change broke format |
| Cache hit rate | Drop > 20% vs. 7d avg | Prompt change breaking cache |
| P95 response length | Increase > 50% vs. 7d avg | Model generating too verbosely |

### Leading Indicators (Weekly Review)

- Regeneration rate trend
- User satisfaction trend (thumbs up/down)
- RAG retrieval recall trend
- Model-specific quality comparisons

---

## Detecting Behavioral Drift

Models update. Prompts change. The system prompt you wrote six months ago may produce different behavior with today's model version. Behavioral drift is insidious because:

- Quantitative metrics (latency, error rate) often don't capture it.
- It's gradual, so no single alert fires.
- It may only manifest on certain query types.

**How to detect drift:**

1. **Golden set regression:** Run your curated golden test set weekly (not just on deploys). Plot quality score over time.

2. **Response length trends:** A model that starts producing longer responses is often showing quality drift (either becoming verbose or adding unnecessary caveats).

3. **Refusal rate trends:** A creeping increase in refusal rate on benign queries often signals model behavior change.

4. **Embedding space shift:** Embed your LLM outputs and track their distribution over time. A shift in the centroid or spread indicates behavioral change.

5. **A/B against a frozen baseline:** Keep a "reference deployment" running a pinned model+prompt combination. Route 5% of traffic to it. If the reference's quality stays flat while production degrades, you've detected a drift.

---

## Logging and Data Retention

### What to Log (And Where)

| Data | Retention | Where |
|------|-----------|-------|
| Full prompt + completion | 30 days | Encrypted, access-controlled storage |
| Metrics (cost, tokens, latency) | 1 year | Metrics store |
| Quality scores | 1 year | Metrics store |
| Traces (no content) | 90 days | Trace store |
| Hashed prompt content | 1 year | Metrics store (for dedup and correlation) |
| User-reported feedback | Indefinite | Product database |

### Privacy Considerations

- Full prompts and completions may contain PII. Apply data retention limits and access controls accordingly.
- Consider pseudonymization: store user ID hashes rather than user IDs in your metrics store.
- In regulated industries (healthcare, finance), you may have specific requirements for what can be logged and for how long.
- For users who have data deletion rights, you need a way to delete their traces.

---

## Operational Runbooks

Good observability is useless without runbooks for acting on what you observe.

### Runbook: Quality Score Drops

1. Check if a prompt version was recently deployed (compare deploy timestamp to when drop started).
2. If yes: roll back prompt, confirm quality recovers, investigate what changed.
3. If no: check if model version changed (provider may have silently updated a model).
4. Run golden set regression test to quantify the regression scope.
5. Sample low-quality responses manually to understand failure pattern.
6. Develop and deploy fix; re-run golden set to confirm.

### Runbook: Cost Spike

1. Check cost by feature to isolate the source.
2. Check P95 request cost vs. P50 — if P95 spikes but P50 is flat, a small number of expensive requests are the cause.
3. Check average output token count — is the model generating longer responses?
4. Check if a specific user or user segment is responsible.
5. If output token count increased: investigate prompt for instructions encouraging verbosity.
6. If a user is responsible: apply rate limiting or investigate for abuse.

### Runbook: Latency Spike

1. Check which pipeline stage is the bottleneck (tracing view).
2. If it's the LLM call: check provider status page; check if model changed; check batch size.
3. If it's retrieval: check vector DB latency; check if corpus grew significantly.
4. If it's guardrails: check classifier latency; consider moving slower checks to async.
5. If it's all stages: suspect infrastructure (GPU memory pressure, network latency).

---

## Observability Stack Recommendations

| Component | Options | Notes |
|-----------|---------|-------|
| Tracing | LangSmith, Langfuse, Arize | LLM-native preferred |
| Metrics | Datadog, Prometheus+Grafana | Standard, integrate LLM-specific metrics |
| Alerting | PagerDuty, OpsGenie | Same as existing infrastructure |
| Log storage | S3 + Athena, BigQuery | For full prompt/response logs |
| Quality eval | Custom (LLM judge) | Build this yourself; no standard tool |

There is no single "full stack" LLM observability tool that excels at all components. Most teams combine an LLM-native tracing tool (Langfuse is common and open source) with their existing metrics and alerting infrastructure.
