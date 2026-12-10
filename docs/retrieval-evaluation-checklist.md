# Retrieval evaluation checklist

- Build a small labeled set of representative queries and relevant document IDs.
- Measure Recall@k and reciprocal rank before tuning retrieval.
- Compare chunk sizes and overlap using the same evaluation set.
- Include unanswerable queries to test abstention.
- Record retrieval latency and inspect failed queries before changing the pipeline.
- Keep evaluation examples separate from prompt-tuning examples.
