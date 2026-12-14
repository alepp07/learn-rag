# Chunking experiments

Compare fixed-size chunks of 256, 512, and 1024 tokens with overlap of 0% and 15%. Use the same tokenizer, documents, embedding model, retrieval depth, and labeled query set for every run.

Record Recall@5, mean reciprocal rank, index size, and median retrieval latency. Map retrieved chunks back to source document IDs before computing document-level metrics, deduplicating IDs in rank order.

Include queries that require evidence spanning paragraph boundaries. Inspect failures alongside aggregate metrics, and select a configuration using validation data rather than the held-out test set.

These configurations are proposed experimental settings, not measured results.
