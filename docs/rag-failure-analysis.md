# RAG failure analysis

Use this checklist when a generated answer is incorrect or unsupported.

| Symptom | Diagnostic check | Potential improvement |
| --- | --- | --- |
| Relevant evidence missing | Inspect retrieved document IDs | Tune chunking or hybrid retrieval |
| Evidence ranked too low | Compare Recall@k and reciprocal rank | Evaluate reranking |
| Evidence retrieved but ignored | Inspect assembled context | Improve context ordering and instructions |
| Unsupported answer | Check claims against source passages | Require citations and abstention |

Record the query, retrieved passages, expected answer, actual answer, and pipeline configuration for each failure. Change one variable at a time and rerun a fixed evaluation set to detect regressions.
