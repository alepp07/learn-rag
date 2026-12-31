# Retrieval cache design

Cache repeated retrieval requests only when the cached results remain valid for the query, index version, retrieval configuration, and caller's authorized source scope.

## Cache key

Include normalized query text, embedding model version, index revision, retrieval depth, filters, and authorization scope. Avoid normalization that changes meaningful identifiers or case-sensitive constraints.

## Invalidation

- Invalidate affected entries when documents are changed or deleted.
- Treat embedding model and index migrations as new cache namespaces.
- Enforce access permissions on every request, including cache hits.
- Use bounded retention and avoid storing sensitive query text unnecessarily.

Evaluate hit rate, latency reduction, stale-result rate, and retrieval quality on repeated and novel queries. These are proposed design considerations, not measured results.
