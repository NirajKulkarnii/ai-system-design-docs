# ai-system-design-notes

> Production-grade notes on designing, scaling, and operating LLM systems.  
> Written for engineers who need to think at the system level — not just call an API.

---

## Contents

| File | What It Covers |
|------|----------------|
| [scaling-llm-systems.md](01-scaling-llm-systems.md) | Horizontal/vertical scaling, batching, caching, load patterns, latency vs throughput tradeoffs |
| [cost-aware-deployment.md](02-cost-aware-deployment.md) | Token economics, model routing, prompt compression, observability for cost |
| [rag-mistakes.md](03-rag-mistakes.md) | The 12 most common RAG failure modes and how to fix them |
| [guardrail-design-patterns.md](04-guardrail-design-patterns.md) | Input/output guardrails, layered defense, latency-preserving designs |
| [evaluation-and-testing.md](05-evaluation-and-testing.md) | LLM eval strategy, regression testing, human-in-the-loop pipelines |
| [prompt-engineering-at-scale.md](06-prompt-engineering-at-scale.md) | Prompt versioning, injection defense, template architecture |
| [architecture-patterns.md](07-architecture-patterns.md) | Agent loops, tool use, orchestration patterns, failure modes |
| [observability.md](08-observability.md) | What to log, trace, alert on — and why LLM observability is different |

---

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

