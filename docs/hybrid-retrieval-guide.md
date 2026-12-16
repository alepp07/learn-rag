# Hybrid retrieval and rank fusion

Hybrid retrieval combines lexical search (useful for exact terms and identifiers) with semantic search (useful for paraphrases and related concepts).

## Reciprocal rank fusion

For each candidate document, sum `1 / (c + rank)` across the ranked lists in which it appears. Ranks start at 1; absent documents contribute zero. A common starting value for `c` is 60.

For example, a document ranked first by lexical search and third by semantic search receives `1/61 + 1/63`, approximately 0.0323.

## Evaluation

- Compare lexical-only, semantic-only and fused retrieval on the same labeled queries.
- Use stable document IDs and deduplicate each ranked list before fusion.
- Report Recall@k, mean reciprocal rank and retrieval latency.
- Include queries containing product codes, abbreviations and paraphrases.
- Tune candidate depth and fusion parameters on validation queries, then evaluate on held-out queries.

These are proposed evaluation steps, not reported benchmark results.
