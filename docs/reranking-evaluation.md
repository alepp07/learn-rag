# Reranking evaluation

Reranking scores a retrieved candidate pool using a more expensive relevance model before selecting evidence for generation.

## Experiment design

1. Retrieve a fixed pool of candidates for each evaluation query.
2. Compare original and reranked ordering at the same output depth.
3. Measure nDCG@k, MRR, Recall@k and added latency.
4. Inspect queries where relevant passages fall below the context cutoff.

A reranker cannot recover relevant documents absent from its candidate pool. Report candidate-pool recall separately from final ranking quality. Tune pool size and output depth on validation queries and keep the final test set held out.

These are proposed evaluation procedures, not measured benchmark results.
