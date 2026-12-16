# Context budgeting and evidence selection

A retrieval-augmented generation pipeline should reserve context space for the question, instructions, retrieved evidence, and generated answer.

## Budget calculation

Given a model context limit of 8,192 tokens, reserve 1,024 for output, 768 for instructions and the question, and 256 for formatting overhead. The remaining evidence budget is 6,144 tokens. These numbers are illustrative rather than model-specific defaults.

## Selection procedure

1. Retrieve a candidate pool and rerank it by relevance.
2. Remove duplicate or substantially overlapping passages while retaining source identifiers.
3. Add passages in ranked order only while they fit the remaining token budget, including citation labels and separators.
4. Preserve evidence needed to answer multi-part questions; diversify across sources when appropriate.
5. If evidence is insufficient, return an explicit uncertainty or abstention rather than inventing details.

Count tokens using the target model's tokenizer when available. Measure answer correctness, evidence coverage, citation support, and end-to-end latency on a fixed evaluation set before adjusting the budget.
