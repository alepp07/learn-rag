# Abstention testing for RAG

A retrieval-augmented generation system should explicitly acknowledge when its evidence is insufficient to answer a question.

## Evaluation cases

- Answerable questions with supporting passages.
- Unanswerable questions with no relevant source.
- Questions containing false assumptions.
- Questions with incomplete or contradictory evidence.

Track accuracy on answerable questions, the abstention rate on unanswerable questions, and unnecessary refusals on answerable questions. Evaluate these metrics together to avoid rewarding systems that refuse every request.

Maintain a fixed held-out test set and tune confidence thresholds using separate validation examples. These procedures describe a proposed evaluation, not measured project results.
