# RAG observability

Track each request through retrieval, reranking, context assembly and generation using a shared trace ID.

## Suggested metrics

- Retrieval: candidate count, empty-result rate and latency.
- Reranking: candidate count and latency.
- Context assembly: selected chunk count and token usage.
- Generation: time to first token, total latency and output token count.
- Quality: citation support and answer correctness on a labeled evaluation set.

## Operational checks

Investigate changes in empty-result rates, latency percentiles and token consumption alongside deployment and index versions. Sample failed requests for review, but redact sensitive user input and retrieved content before logging. Configure retention and access controls for traces.

These metrics are proposed monitoring targets rather than measured project results.
