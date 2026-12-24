# Embedding index maintenance

Store a stable document ID, source revision, chunk ID, embedding model version and preprocessing version alongside every vector.

## Incremental updates

- Hash normalized source content to identify unchanged documents.
- Reprocess changed documents and replace their old chunks.
- Remove vectors for deleted documents.
- Validate that source IDs and metadata remain consistent after updates.

## Model migrations

Do not mix embeddings produced by incompatible models in the same vector space. Build a separate index for the new model, compare retrieval metrics and latency on a fixed query set, and switch traffic only after validation. Retain the previous index until rollback is no longer required.

Monitor indexing failures, stale documents, index size and retrieval quality over time.
