# LLM Architecture Patterns

> The right architecture depends on your reliability requirements, latency budget, and how much autonomy you're willing to give the model. These patterns range from fully deterministic pipelines to full autonomous agents, with different tradeoffs at each level.

---

## The Autonomy Spectrum

```
Low autonomy                                          High autonomy
     │                                                      │
     ▼                                                      ▼
Single LLM Call → Fixed Pipeline → DAG → ReAct Agent → Multi-Agent System
     │                │                │          │              │
  Simplest         Predictable    Flexible   Adaptive       Most powerful
  Cheapest         Auditable      Moderate   Complex         Hardest to
  No memory        No branching   risk       state mgmt      control
```

More autonomy means more capability and more ways to fail. Escalate only when simpler architectures genuinely can't solve the problem.

---

## Pattern 1: Single LLM Call

**When to use:** The task is well-defined, has a known input/output structure, and doesn't require external information retrieval.

**Design:**
```
Input → System Prompt + User Message → LLM → Parsed Output
```

**Failure modes:**
- Model produces output in wrong format → Use structured output / JSON mode
- Model produces inconsistent quality → Add few-shot examples to prompt
- Model drifts over time → Evaluation and regression tests

**The key design question:** Can you fully specify what a correct response looks like? If yes, this is often the right choice. Don't reach for RAG or agents when a well-crafted prompt on a capable model will do.

---

## Pattern 2: Fixed Pipeline (Chains)

Multiple LLM calls in sequence, where each step's output feeds the next.

```
Input
  │
  ▼
[Step 1: Extract intent]
  │ { intent, entities }
  ▼
[Step 2: Route to appropriate handler]
  │ { handler_type, context }
  ▼
[Step 3: Generate response for handler type]
  │
  ▼
Output
```

**When to use:** The task has multiple distinct sub-tasks that are hard to accomplish in one call. Example: "classify the support ticket, then draft a response appropriate for that category."

**Benefits:**
- Each step is independently testable and debuggable.
- You can use different (and appropriately-sized) models for each step.
- Clear audit trail of intermediate states.

**Failure modes:**
- **Error amplification:** Errors in early steps compound. A misclassified intent in step 1 causes wrong behavior in all subsequent steps.
- **Latency multiplication:** Each step adds latency. Three 800ms calls = 2.4s minimum.

**Mitigation:** Add validation between steps. If step 1's output doesn't match expected schema or has low confidence, fail fast rather than passing garbage downstream.

```python
def pipeline(input_text: str) -> Output:
    # Step 1
    intent_result = extract_intent(input_text)
    if intent_result.confidence < 0.7:
        return fallback_response("low_confidence_intent")
    
    # Step 2
    routed = route_to_handler(intent_result)
    if routed.handler_type not in VALID_HANDLERS:
        return fallback_response("unknown_handler")
    
    # Step 3
    return generate_response(routed)
```

---

## Pattern 3: Branching Pipelines (DAGs)

Conditional execution based on intermediate results. The pipeline is a directed acyclic graph, not a linear chain.

```
Input
  │
  ▼
[Classifier]
  ├── "simple" ──────────────────────► [Fast response path]
  ├── "needs_retrieval" ─► [RAG] ────► [RAG response path]
  └── "needs_human" ──────────────────► [Escalation path]
```

**When to use:** Different input types require genuinely different processing paths. The classifier overhead is worth it if it allows cheap processing for simple cases.

**Benefits:**
- Cost optimization: simple cases take the cheap path.
- Latency optimization: simple cases get fast responses.
- Each path is independently optimizable.

**Failure modes:**
- **Classification errors:** If the routing classifier is wrong, the wrong path runs.
- **Path coverage gaps:** A new input type falls through to an inappropriate path.

**Design principle:** Every branch should have a "fallback to more capable path" option. A classifier that's uncertain between "simple" and "needs_retrieval" should default to "needs_retrieval" — paying a small extra cost to avoid quality loss.

---

## Pattern 4: ReAct (Reasoning + Acting)

The model iterates: reason about the problem, choose a tool action, observe the result, reason again, and continue until it has an answer.

```
User Query
    │
    ▼
[LLM: Think about what to do next]
    │ Thought: "I need to look up the current price"
    ▼
[LLM: Choose action]
    │ Action: search("product pricing")
    ▼
[Tool: Execute]
    │ Observation: "$49.99/month"
    ▼
[LLM: Reason about observation]
    │ Thought: "Now I have the price. I can answer the question."
    ▼
[LLM: Generate final answer]
```

**When to use:** The task requires information from external sources, and the specific sources needed depend on the query. The model needs to decide what to look up based on what it finds.

**The critical design choices:**

**Tool design:** Tools should be coarse-grained enough that one tool call gives the model useful information, but fine-grained enough that the model doesn't need to process enormous tool outputs. A `search_knowledge_base(query)` tool is better than a `get_full_document(doc_id)` tool if the full document is 50,000 tokens.

**Max iterations:** Always set a hard limit. Without it, a confused or misbehaving agent will loop indefinitely. 5–10 iterations is usually sufficient; more than that is a signal the agent is lost.

**Observation formatting:** How you present tool outputs to the model matters. Include enough context (source, freshness, relevance score) without drowning the model in raw data.

**Failure modes:**
- **Reasoning loops:** The model keeps calling the same tool with slight variations without converging.
- **Tool misuse:** The model uses tools in unintended ways (e.g., using a search tool to attempt to execute code).
- **Context window overflow:** A long ReAct loop with large tool outputs exhausts the context window.

```python
async def react_loop(query: str, tools: list[Tool], max_iterations: int = 8):
    messages = [{"role": "user", "content": query}]
    
    for i in range(max_iterations):
        response = await llm.complete(messages, tools=tools)
        
        if response.stop_reason == "end_turn":
            return response.content  # Model has an answer
        
        if response.stop_reason == "tool_use":
            for tool_call in response.tool_calls:
                # Authorization check before every tool call
                if not is_authorized(tool_call):
                    messages.append(tool_error("Not authorized"))
                    continue
                
                result = await tools[tool_call.name].execute(tool_call.params)
                messages.append(tool_result(tool_call.id, result))
    
    # Exceeded max iterations
    return fallback_response("agent_iteration_limit")
```

---

## Pattern 5: Plan-and-Execute

Instead of deciding one step at a time (ReAct), the model first creates a full plan, then executes it.

```
[Planner LLM]
  "Step 1: Look up customer account
   Step 2: Check order history  
   Step 3: Verify refund eligibility
   Step 4: Draft response"
       │
       ▼
[Executor] (could be another LLM or deterministic code)
  Execute each step sequentially, passing results to next step
```

**When this is better than ReAct:**
- The task is well-defined enough that you can plan upfront.
- You want to show the user what the agent is going to do before it does it (and potentially allow cancellation).
- You need to parallelize steps (independent steps in the plan can run concurrently).

**When ReAct is better:**
- The next step depends on what you find in the current step.
- You can't know the full plan until you've done some exploration.

**The cancellation window:** Plan-and-execute naturally creates a moment where the human can review and approve the plan. This is the right place to add human-in-the-loop checkpoints for high-stakes actions.

---

## Pattern 6: Multi-Agent Systems

Multiple specialized agents collaborating, often orchestrated by a router or coordinator agent.

```
User Request
    │
    ▼
[Orchestrator Agent]
    ├── "This needs research" ─────► [Research Agent]
    ├── "This needs code" ─────────► [Code Agent]
    └── "This needs summarization" ► [Summary Agent]
                                          │
                                          ▼
                                [Orchestrator synthesizes]
```

**When to use:** Tasks are genuinely multi-domain and benefit from specialization. A research agent can be optimized for search and synthesis; a code agent can be optimized for code generation and execution. The overhead is worth it when specialization improves quality significantly.

**When NOT to use:** When a single capable model could handle the task. Multi-agent systems are expensive, slow, and hard to debug. Don't add complexity without a measurable quality benefit.

**The hard problems in multi-agent systems:**

**State consistency:** Multiple agents operating concurrently can create race conditions or inconsistent state. A code agent and a documentation agent working on the same artifact simultaneously may produce conflicting outputs.

**Error propagation:** An error in one agent's output, if used as input to another agent, produces compound errors. Design explicit validation between agent handoffs.

**Trust boundaries:** Should Agent B trust Agent A's outputs, or verify them independently? Blind trust creates exploitable paths (if an attacker can control Agent A's outputs, they control Agent B's behavior). Verify at trust boundaries.

**Observability:** Debugging a multi-agent system where you can't see each agent's full input/output is extremely difficult. Log everything.

---

## Designing for Failure

### Idempotency

LLM calls can and do fail: timeouts, rate limits, API errors. Design agents so that retrying a failed step is safe.

- Tool calls should be idempotent where possible (calling "get_order_status" twice is fine; calling "place_order" twice is not).
- Maintain a transaction log of completed steps so retries can resume from the last successful checkpoint.

### Graceful Degradation

Define a fallback path for every possible failure:

```python
DEGRADATION_LADDER = [
    ("full_rag_agent", FULL_AGENT),
    ("rag_only", RAG_PIPELINE),
    ("cached_answer", CACHE_LOOKUP),
    ("fallback_message", STATIC_FALLBACK)
]

async def handle_with_degradation(query):
    for name, handler in DEGRADATION_LADDER:
        try:
            return await handler(query)
        except Exception as e:
            log_failure(name, e)
            continue
    
    # This should never happen, but just in case
    return "I'm having trouble answering right now. Please try again later."
```

### Human-in-the-Loop Checkpoints

For any action with significant consequences, build in a confirmation step before execution:

- **Soft checkpoint:** Show the user what the agent plans to do and give them 5 seconds to cancel.
- **Hard checkpoint:** Require explicit user confirmation before proceeding.
- **Escalation checkpoint:** If the agent's confidence is below a threshold, route to a human operator.

The checkpoint placement depends on your risk tolerance and the irreversibility of the action.

---

## Architecture Selection Guide

| Question | Answer → Architecture |
|----------|-----------------------|
| Can a single prompt solve it? | Yes → Single LLM call |
| Does it need external data? | Yes, fixed sources → RAG pipeline |
| Does it need to choose what data to look up? | Yes → ReAct |
| Does it need to execute actions? | Yes, ordered → Plan-and-execute |
| Does it need parallel specialization? | Yes → Multi-agent |
| Are consequences reversible? | No → Add human-in-the-loop checkpoint |
| Is it a batch/offline job? | Yes → Favor throughput over latency |

When in doubt: start simpler and escalate. A single LLM call that works is better than a multi-agent system that breaks in complex ways.
