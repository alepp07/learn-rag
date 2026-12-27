# Citation validation in RAG

Validate generated citations against the sources actually included in the model's context.

## Checks

- Every cited source ID must exist in the assembled context.
- Each factual claim should be supported by the associated passage, not merely a related document.
- Store source revisions and passage offsets so citations remain traceable after index updates.
- Flag conflicting evidence and unsupported claims for review or abstention.

## Evaluation

On a labeled test set, measure citation precision (supported citations divided by all citations) and claim coverage (supported factual claims divided by factual claims requiring evidence). Report the handling of empty denominators explicitly. Include cases with distractors, conflicting sources, and missing evidence.

These are proposed validation checks, not measured project results.
