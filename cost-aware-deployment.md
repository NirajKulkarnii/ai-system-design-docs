# Cost-Aware Deployment

> LLM costs are non-linear, invisible until they explode, and almost always the result of a small number of fixable decisions. This document gives you the mental model and the tools.

---

## Token Economics

Almost everything in LLM cost reduces to: **how many tokens are you processing, and at what price?**

```
Total Cost = (input_tokens × input_price) + (output_tokens × output_price)
```

For most providers, output tokens cost 2–5x more than input tokens. This has two implications:

1. Long outputs are expensive. A system that generates verbose responses is burning money.
2. Caching input tokens (via prompt caching APIs) has high ROI when you have large, reused system prompts.

### The Hidden Cost Drivers

Most engineers focus on per-request cost. The real cost explosions come from:

**Unbounded output length.** A bug that removes `max_tokens` from one API call, a prompt that encourages verbose responses, a user who asks the model to "explain everything" — all of these can generate 10–100x more output tokens than expected. Always set `max_tokens` at the infrastructure layer, independent of application logic.

**Context window bloat.** Every turn in a multi-turn conversation appends to the context. By turn 20, you're processing the entire conversation history on every request. Without summarization or truncation, costs grow O(n²) with conversation length.

**Redundant reprocessing.** If your pipeline processes the same document multiple times (e.g., retrieval augmented generation that re-embeds on every request, or a system prompt that gets reprocessed without caching), you're paying for the same tokens repeatedly.

**Retry amplification.** A 10% retry rate on a $0.01 request means average cost is $0.011. But if retries involve sending the full context again, the cost is $0.02 — a 100% increase. Track retry rates and their cost impact explicitly.

---

## Model Selection and Routing

The single highest-leverage cost decision is which model you use. A 70B model might cost 10–20x more per token than a 7B model. If 80% of your requests can be handled by the smaller model, you've cut costs by 80% on those requests.

### The Routing Architecture

```
Incoming Request
       │
       ▼
  Router (fast, cheap)
   ├── Simple / Low complexity → Small Model (7B–13B)
   ├── Medium complexity       → Medium Model (30B–70B)
   └── High complexity / RAG  → Large Model (70B+)
```

The router itself needs to be fast and cheap — ideally a small classifier or a lightweight model. Its classification latency should be < 50ms.

### What Makes a Good Routing Signal?

**Task type:** Classification, extraction, summarization, and simple Q&A route to small models well. Reasoning, code generation, and complex synthesis need larger models.

**Query complexity:** Proxy signals include query length, presence of multi-step instructions, domain specificity. A short, common question routes to a small model; a long, nuanced query routes up.

**Confidence routing:** Let the small model respond with a confidence estimate (or use a calibration layer). If confidence < threshold, re-route to a larger model. This adds latency for re-routes but reduces cost on the happy path.

**User/session tier:** Enterprise customers paying for higher SLAs get routed to better models by default. Free-tier users get smaller models.

### Routing Metrics to Track

- Routing accuracy (how often does the router pick the right model?)
- Cost per routing decision (the router has its own cost)
- Quality delta (do users notice when they're served by a smaller model?)
- Escalation rate (what fraction of requests escalate to larger models?)

---

## Prompt Compression and Efficiency

The cheapest token is the one you never send.

### System Prompt Auditing

Most system prompts grow over time as engineers add instructions, examples, and guardrails. Audit your system prompts regularly:

- Remove redundant instructions (the model doesn't need to be told the same thing five different ways)
- Remove examples that aren't necessary for the model to understand the task
- Remove defensive instructions that are now handled by guardrail layers
- Use concise phrasing — "Respond in JSON" vs "Please make sure that all of your responses are formatted as valid JSON objects"

A well-audited system prompt is often 30–50% shorter than the original with no quality loss.

### Dynamic Context Injection

Instead of including all context in every request, inject only what's needed:

```python
# Bad: always include full document
prompt = f"{system_prompt}\n\nDocument:\n{full_document}\n\nQuestion: {user_question}"

# Better: include only relevant chunks
relevant_chunks = retrieve(user_question, full_document, top_k=3)
prompt = f"{system_prompt}\n\nRelevant context:\n{relevant_chunks}\n\nQuestion: {user_question}"
```

This is the core of RAG, but the principle applies everywhere: inject the minimum context needed.

### Conversation Summarization

For multi-turn conversations, replace full history with a rolling summary:

```python
def manage_context(messages: list, max_tokens: int) -> list:
    if count_tokens(messages) < max_tokens * 0.7:
        return messages
    
    # Summarize oldest messages
    old_messages = messages[:-6]  # Keep last 3 turns verbatim
    summary = summarize(old_messages)  # Use a cheap model for this
    
    return [
        {"role": "system", "content": f"Conversation summary: {summary}"},
        *messages[-6:]
    ]
```

The key design choice: summarize with a cheap model, not the same model you're using for inference.

### Few-Shot Example Selection

Static few-shot examples in prompts are expensive. Retrieve examples dynamically based on the query:

- Embed all your examples offline.
- At runtime, find the top-k most similar examples to the current query.
- Include only those in the prompt.

This often improves quality (more relevant examples) and reduces cost (fewer examples per request).

---

## Caching for Cost Reduction

### Prompt Caching APIs

Providers like Anthropic and OpenAI now offer prompt caching — the provider caches the KV activations for the prefix of your prompt, and charges you a fraction of the normal input token price on cache hits.

**Designing for cache hits:**
- Put static content (system prompt, tool schemas, retrieved documents that don't change) at the very beginning of the prompt.
- Put dynamic content (user message, session-specific data) at the end.
- Cache breakpoints must be at token boundaries that match previous requests exactly.

A 4,000-token system prompt costs $0.012 per request at $3/M tokens. With 90% cache hit rate and 90% cache discount, the effective cost drops to $0.0012 — a 10x reduction on that portion.

### Output Caching

For deterministic or near-deterministic queries, cache the full output:

```python
cache_key = hash(model_id + prompt_text)
if cached := cache.get(cache_key, ttl=3600):
    return cached

response = llm.complete(prompt)
cache.set(cache_key, response)
return response
```

**When to cache outputs:**
- FAQ-style queries with predictable answers
- Template-heavy outputs (generating the same type of report repeatedly)
- Responses to identical inputs in batch jobs

**When NOT to cache outputs:**
- Any personalized content
- Queries where freshness matters
- Creative or non-deterministic generation (temperature > 0)

---

## Cost Observability

You cannot manage what you don't measure. Cost observability for LLM systems requires specific instrumentation.

### What to Instrument

Every LLM call should emit:

```json
{
  "request_id": "...",
  "timestamp": "...",
  "model": "claude-3-5-sonnet",
  "feature": "chat",
  "user_tier": "pro",
  "prompt_tokens": 1247,
  "completion_tokens": 312,
  "cache_hit": true,
  "cache_tokens_read": 800,
  "total_cost_usd": 0.00341,
  "latency_ms": 1823,
  "retry_count": 0
}
```

### The Cost Dashboards You Actually Need

**Cost by feature:** Which features are the most expensive? This tells you where to invest in optimization.

**Cost per user/session:** Who are your most expensive users? (Often a small number of power users drive a large fraction of cost.) Do you have appropriate tier limits?

**Cost trend vs. traffic trend:** If cost is growing faster than traffic, you have a unit economics problem. If cost is flat while traffic grows, your optimizations are working.

**P95 request cost:** The average hides expensive outliers. A p95 request cost 10x the mean suggests unbounded output or context.

**Cache hit rates:** For prompt caching and output caching. A declining hit rate is often an early signal of prompt changes breaking cache keys.

### Budgets and Alerts

Set hard budget limits before you need them:

- **Per-user daily limit:** Prevents a single user from burning your budget.
- **Per-feature budget:** Lets you kill one expensive feature without impacting others.
- **Anomaly detection:** Alert on cost spikes > 3σ from the trailing 7-day average.
- **Projection alerts:** If current burn rate will exceed monthly budget before month-end, alert with 5 days of warning.

---

## Cost Optimization Checklist

Work through these in order of effort vs. impact:

**Quick wins (< 1 day each):**
- [ ] Set `max_tokens` at the infrastructure layer on every request
- [ ] Enable prompt caching for system prompts > 1,000 tokens
- [ ] Audit system prompt for redundancy; target 30% reduction
- [ ] Add cost logging to every LLM call
- [ ] Add per-user and per-feature cost dashboards

**Medium effort (1–2 weeks):**
- [ ] Implement conversation summarization for multi-turn chat
- [ ] Switch batch/async workloads to smaller or cheaper models
- [ ] Add semantic output caching for FAQ-style workloads
- [ ] Implement dynamic few-shot example selection
- [ ] Add model routing (small model for simple queries)

**Larger investments (1+ months):**
- [ ] Build a confidence-based routing layer with quality measurement
- [ ] Implement RAG with aggressive context pruning
- [ ] Develop fine-tuned small model for your most common task type
- [ ] Build cost prediction model for capacity planning

---

## The Fine-Tuning Cost Argument

Fine-tuning a small model on your specific task is a common cost optimization strategy. The economics:

- **Training cost:** One-time. For a 7B model, fine-tuning on 10k examples costs $50–500.
- **Inference cost:** Smaller model, lower cost per token. A 7B model costs ~10x less than a 70B model.
- **Quality:** A fine-tuned 7B often matches or beats a general-purpose 70B model on the specific task it was trained for.

**When fine-tuning makes sense:**
- You have a high-volume, narrow task (classification, extraction, a specific format)
- You have at least 500–1,000 high-quality examples
- The task is well-defined and doesn't require generalization
- Your volume is high enough that training cost is recovered in < 1 month of inference savings

**When fine-tuning doesn't make sense:**
- Broad, generalist tasks (you'd need too much data)
- Rapidly changing task requirements (fine-tuned models need retraining)
- Low volume (training cost never pays back)
- You need the full reasoning ability of a frontier model
