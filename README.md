# ai-system-design-notes

> Production-grade notes on designing, scaling, and operating LLM systems.  
> Written for engineers who need to think at the system level — not just call an API.

---

## Contents

| File | What It Covers |
|------|----------------|
| [01-scaling-llm-systems.md](01-scaling-llm-systems.md) | Horizontal/vertical scaling, batching, caching, load patterns, latency vs throughput tradeoffs |
| [02-cost-aware-deployment.md](02-cost-aware-deployment.md) | Token economics, model routing, prompt compression, observability for cost |
| [03-rag-mistakes.md](03-rag-mistakes.md) | The 12 most common RAG failure modes and how to fix them |
| [04-guardrail-design-patterns.md](04-guardrail-design-patterns.md) | Input/output guardrails, layered defense, latency-preserving designs |
| [05-evaluation-and-testing.md](05-evaluation-and-testing.md) | LLM eval strategy, regression testing, human-in-the-loop pipelines |
| [06-prompt-engineering-at-scale.md](06-prompt-engineering-at-scale.md) | Prompt versioning, injection defense, template architecture |
| [07-architecture-patterns.md](07-architecture-patterns.md) | Agent loops, tool use, orchestration patterns, failure modes |
| [08-observability.md](08-observability.md) | What to log, trace, alert on — and why LLM observability is different |

---

## Philosophy

These notes assume you've already shipped something with an LLM and hit real problems. They skip "what is a token" and focus on decisions that matter at scale:

- **Tradeoffs over recipes.** Every system has different latency, cost, and quality constraints. These notes explain *why* you'd choose one approach over another.
- **Failure modes first.** Understanding how systems break is more useful than a happy-path tutorial.
- **Concrete over abstract.** Numbers, decision criteria, and architecture sketches are preferred over vague advice.

---

## Who This Is For

- Staff/principal engineers designing LLM-powered products
- ML engineers moving from model training to inference systems
- Platform engineers building internal LLM infrastructure
- Technical leads reviewing architecture decisions

---

## Contributing

Add a note, fix an error, or extend a section. Keep the same style: direct, concrete, and tradeoff-aware.
