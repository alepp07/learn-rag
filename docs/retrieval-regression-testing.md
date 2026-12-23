# Retrieval regression testing

Maintain a versioned set of representative queries with relevant source document IDs to detect retrieval regressions after changes to embeddings, preprocessing, chunking or ranking.

## Test workflow

1. Freeze the document snapshot and evaluation queries.
2. Run the old and proposed configurations using identical retrieval depths.
3. Compare Recall@k, MRR, and median and p95 retrieval latency.
4. Inspect individual queries with reduced recall before approving the change.
5. Save configuration versions and per-query results so the evaluation can be reproduced.

## Example acceptance criteria

For an illustrative baseline Recall@5 of 0.80, an absolute tolerance of 0.02 permits a candidate score of at least 0.78. A separate latency threshold may also be appropriate. Set thresholds before running the evaluation and adapt them to the application's requirements.

These are suggested testing procedures, not measured project results.
