# Retrieval metrics reference

- Recall@k: proportion of all relevant documents retrieved in the first k results.
- Precision@k: proportion of the first k results that are relevant (use a fixed k denominator when comparing systems).
- Reciprocal rank: 1 divided by the rank of the first relevant result, or zero if none is retrieved. MRR averages this value across queries.

## Worked example

For relevant document IDs A and C, suppose the first three retrieved IDs are B, A, and D. Recall@3 is 1/2, Precision@3 is 1/3, and reciprocal rank is 1/2.

Deduplicate document IDs before computing document-level metrics for chunk-based indexes. Report the number of evaluated queries, the cutoff k, and the policy for queries without relevant documents. Evaluate answer correctness separately from retrieval quality.
