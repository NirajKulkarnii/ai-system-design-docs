# Common RAG Mistakes

> Most RAG systems fail not because of bad models, but because of bad data pipelines, poor retrieval design, and a misunderstanding of what "grounding" actually means.

---

## A Mental Model for RAG Failure

RAG failures fall into three categories:

1. **Retrieval failures:** The right information was not retrieved.
2. **Generation failures:** The right information was retrieved but the model didn't use it correctly.
3. **System failures:** The pipeline itself (chunking, indexing, embedding, ranking) introduced problems that cause both of the above.

Most teams debug generation when the real problem is retrieval. The fastest way to diagnose: give the model the correct context manually and see if it answers correctly. If yes, you have a retrieval problem. If no, you have a generation or prompt problem.

---

## Mistake 1: Naive Fixed-Size Chunking

**What happens:** Documents are split into chunks of N tokens (e.g., 512) with a sliding window overlap. Chunks are indexed and retrieved independently.

**Why it fails:** Meaning doesn't align with token boundaries. A chunk that starts mid-sentence or ends before a key qualifier ("...unless the following exceptions apply") is worse than useless — it actively misleads the model.

**The fix:** Chunk semantically, not mechanically.
- Split on paragraph, section, or sentence boundaries.
- Use a small model to identify natural breakpoints if documents are unstructured.
- For structured data (tables, lists), keep logical units together even if they exceed your target chunk size.
- Consider **hierarchical chunking**: maintain both large chunks (for context) and small chunks (for precision), retrieve small chunks, and return the parent chunk to the model.

---

## Mistake 2: Embedding the Wrong Thing

**What happens:** The chunk text is embedded and used for retrieval. The query is embedded and matched against chunk embeddings.

**Why it fails:** Chunks often don't contain the vocabulary a user query would use. A chunk about "myocardial infarction management" won't match a query about "what to do if someone has a heart attack."

**The fix: hypothetical document embedding (HyDE)**

Instead of embedding the query directly, ask an LLM to generate a hypothetical answer, then embed that. The hypothetical answer uses the same vocabulary as the document corpus.

```python
# Standard retrieval
query_embedding = embed(user_query)

# HyDE retrieval  
hypothetical_answer = llm.complete(f"Answer briefly: {user_query}")
query_embedding = embed(hypothetical_answer)
```

This reliably improves recall at the cost of one extra LLM call (use a cheap model).

**Alternative: embed a question that each chunk answers.** For each chunk, generate a set of questions the chunk could answer, and add those to the index. Retrieval matches query-to-question, which is a more natural similarity.

---

## Mistake 3: Treating Retrieval as a Binary Pass/Fail

**What happens:** The top-k chunks are retrieved and passed to the model. If they're not relevant enough, the model either hallucinates or says "I don't know."

**Why it fails:** Retrieval quality varies. Sometimes the top chunk is perfect; sometimes the top chunk is tangentially related. The model doesn't know which case it's in unless you tell it.

**The fix:** Include relevance metadata and let the model reason about it.

```python
retrieved_chunks = [
    {
        "content": "...",
        "relevance_score": 0.91,
        "source": "policy-v2.pdf",
        "section": "Section 4.2"
    },
    ...
]
```

A well-prompted model can use this signal: "If the relevance score of your sources is below 0.7, acknowledge that you may not have sufficient information."

Also: **never pass all top-k chunks if some are irrelevant.** Use a reranker to filter after initial retrieval (see Mistake 5).

---

## Mistake 4: Ignoring Chunk Ordering in the Context Window

**What happens:** Retrieved chunks are passed to the model in retrieval score order (highest score first).

**Why it fails:** LLMs have a known recency bias — they weight information at the end of the context more heavily than information in the middle. Putting the most relevant chunk at position 0 in a 10-chunk context window puts it in the zone of least attention.

**The fix:** Apply "lost in the middle" mitigation.
- Put the most relevant chunk at the beginning *or* the end of the context.
- Put lower-relevance chunks in the middle.
- If using multiple chunks, use a "sandwich" pattern: most relevant → less relevant → second-most relevant.

This is a free quality improvement that requires zero infrastructure changes.

---

## Mistake 5: Skipping the Reranker

**What happens:** Initial retrieval via vector similarity returns top-k chunks. These are passed directly to the model.

**Why it fails:** Vector similarity is a proxy for relevance, not actual relevance. Embedding models compress meaning; they lose nuance. A BM25 match on exact keywords may be more relevant than a semantically similar but factually unrelated chunk.

**The fix:** Two-stage retrieval.

```
Stage 1: Vector search (fast, approximate)
  → Retrieve top-50 candidates

Stage 2: Reranker (slower, more accurate)
  → Re-score all 50 against the query
  → Return top-5 to the model
```

Rerankers (cross-encoders like BGE-Reranker, Cohere Rerank, or a small custom model) jointly encode the query and document together, allowing much more nuanced relevance scoring than independent embeddings.

**Cost:** ~100ms for a fast reranker on 50 candidates. Almost always worth it.

---

## Mistake 6: Not Deduplicating Retrieved Chunks

**What happens:** Multiple chunks from the same document or with overlapping content are all retrieved and passed to the model.

**Why it fails:**
- Wastes context window tokens with redundant information.
- Can create the illusion of consensus ("three sources say the same thing") when it's actually one source appearing multiple times.
- Confuses attribution — the model may cite "multiple documents" when only one document supports the claim.

**The fix:**
- Deduplicate chunks by source document before passing to the model.
- Use **maximal marginal relevance (MMR)** retrieval, which penalizes retrieved documents that are similar to already-retrieved documents.
- Set a hard limit of N chunks per source document.

---

## Mistake 7: Embedding Metadata Separately from Content

**What happens:** Document metadata (title, date, author, section header) is stored separately from chunk content, not embedded.

**Why it fails:** A query like "find the most recent policy on expense reports" can't be answered by vector search alone — you need to reason about the "most recent" dimension, which requires the date metadata. Similarly, "what does Section 3.4 say about X" requires section awareness during retrieval.

**The fix:** Enrich chunk content before embedding.

```python
def prepare_chunk_for_embedding(chunk, metadata):
    return f"""
Title: {metadata['title']}
Date: {metadata['date']}
Section: {metadata['section']}
---
{chunk['content']}
"""
```

This "metadata stuffing" means the embedding captures document-level context, not just the local chunk semantics. It dramatically improves retrieval for queries that have metadata dimensions.

For date/numeric filtering, also add **metadata filters** to your vector database query — use structured filtering for what can be filtered exactly, and vector similarity for the semantic component.

---

## Mistake 8: Never Testing Retrieval in Isolation

**What happens:** Teams evaluate the RAG system end-to-end (query → final answer). When quality is poor, they tune the prompt or switch models.

**Why it fails:** If retrieval is returning wrong or irrelevant chunks, no prompt engineering will save you. You've misdiagnosed the problem.

**The fix:** Evaluate retrieval separately with its own metrics.

**Retrieval metrics:**
- **Recall@k:** For a given query with known relevant documents, are those documents in the top-k retrieved results?
- **Precision@k:** Of the top-k retrieved results, what fraction are actually relevant?
- **MRR (Mean Reciprocal Rank):** How highly ranked is the first relevant document?

**Building a retrieval eval set:**
1. Sample 100–500 representative queries from production logs.
2. Have humans (or a capable LLM) label which documents are relevant for each query.
3. Run your retrieval system against this set and compute metrics.
4. When you change any part of the pipeline (embedding model, chunk size, reranker), re-run.

---

## Mistake 9: Trusting LLM Faithfulness by Default

**What happens:** The model is given retrieved context and asked to answer based on it. The answer is assumed to be grounded in the retrieved documents.

**Why it fails:** LLMs will blend retrieved context with parametric knowledge (what they learned during training). If the context is incomplete or slightly ambiguous, the model fills in gaps from its own knowledge — which may contradict the authoritative source.

**The fix: faithfulness evaluation.**

After generation, verify that the model's answer is actually supported by the retrieved context. A lightweight faithfulness check:

```python
check_prompt = f"""
Context: {retrieved_context}

Answer: {model_answer}

Is every factual claim in the answer directly supported by the context?
Respond with: FAITHFUL, PARTIALLY_FAITHFUL, or NOT_FAITHFUL
Then list any claims not supported by the context.
"""
faithfulness = cheap_model.complete(check_prompt)
```

Run this on a sample of production traffic. If PARTIALLY_FAITHFUL or NOT_FAITHFUL rates are high, strengthen your prompt with explicit grounding instructions:

```
Answer the question using ONLY the information in the provided context.
If the context does not contain enough information to answer, say so explicitly.
Do not use any knowledge beyond what is in the context.
```

---

## Mistake 10: Static Embeddings for Evolving Corpora

**What happens:** Documents are indexed once. The embedding model is never updated. Retrieval degrades as the corpus evolves.

**Why it fails:**
- New documents added to the corpus may not match the embedding space of old documents if the embedding model changed.
- Domain language evolves (new product names, new terminology) and the original embedding model doesn't capture it.
- If you swap embedding models at some point, old and new embeddings are in different vector spaces and cannot be compared.

**The fix:**
- Re-embed the entire corpus when you change the embedding model. Yes, this is expensive. Budget for it.
- Track embedding model version as a metadata field.
- Test retrieval quality regularly (monthly at minimum) against your evaluation set.
- For fast-moving corpora, consider online embedding updates for the most recent documents.

---

## Mistake 11: Ignoring Query Preprocessing

**What happens:** Raw user queries are embedded and used for retrieval as-is.

**Why it fails:**
- Users write informal, ambiguous queries that don't match document language.
- Typos and abbreviations reduce embedding quality.
- Multi-part queries ("what is X and how does it relate to Y") are hard for a single embedding to capture.

**The fix:**
- **Query expansion:** Rewrite the query to multiple alternative phrasings, retrieve for all, merge results.
- **Query decomposition:** Break complex queries into sub-queries, retrieve for each, synthesize.
- **Intent classification:** Route different query types to different retrieval strategies.

```python
def preprocess_query(query: str) -> list[str]:
    # Rewrite to multiple phrasings
    rewrites = llm.complete(f"""
    Generate 3 alternative phrasings of this search query, 
    each capturing the same intent but using different vocabulary:
    Query: {query}
    Return as JSON list.
    """)
    return [query] + rewrites
```

---

## Mistake 12: Not Handling the "Out of Scope" Case

**What happens:** When a query has no good answer in the document corpus, the model either hallucinates an answer or gives a generic response. Both erode user trust.

**Why it fails:** There's no explicit mechanism to detect low retrieval confidence and respond appropriately.

**The fix: design the "I don't know" path explicitly.**

1. If max retrieval score < threshold: return a designed fallback response, not a model hallucination.
2. Train users to understand the system's scope.
3. Log queries that hit the fallback — they're signals that your corpus has gaps.

```python
RETRIEVAL_CONFIDENCE_THRESHOLD = 0.65

results = retrieve(query)
if results[0].score < RETRIEVAL_CONFIDENCE_THRESHOLD:
    return {
        "answer": "I don't have reliable information to answer this question. "
                  "Consider contacting [support channel] for help.",
        "retrieval_confidence": "low",
        "sources": []
    }
```

Explicit "I don't know" behavior is a feature, not a failure.

---

## RAG Evaluation Framework Summary

| Layer | What to Measure | Tools |
|-------|----------------|-------|
| Chunking | Chunk coherence, average chunk size, orphaned chunks | Manual inspection |
| Embedding | Intra-cluster similarity, cross-query separation | UMAP visualization |
| Retrieval | Recall@k, Precision@k, MRR | Custom eval set |
| Reranking | NDCG@k, delta vs. no-reranking | Labeled eval set |
| Generation | Faithfulness, answer relevance, completeness | LLM-as-judge |
| End-to-end | User satisfaction, task completion rate | A/B tests, human eval |
