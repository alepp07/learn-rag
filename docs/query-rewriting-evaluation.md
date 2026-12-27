# Query rewriting evaluation

Query rewriting converts a user question into one or more search-friendly queries. It can help resolve conversational references or improve retrieval for ambiguous terms.

## Evaluation design

- Compare original queries against rewritten queries using the same index and retrieval depth.
- Include follow-up questions, abbreviations, exact identifiers, and ambiguous requests.
- Measure Recall@k, mean reciprocal rank, and end-to-end latency.
- Check whether rewrites preserve the user's intent and important constraints.
- Retain the original query as a fallback when rewriting fails.

For multi-query retrieval, deduplicate candidates by stable document ID before reranking. Record rewrite prompts and model versions for reproducibility.

Evaluate on held-out queries before deploying changes; these are proposed procedures, not measured results.
