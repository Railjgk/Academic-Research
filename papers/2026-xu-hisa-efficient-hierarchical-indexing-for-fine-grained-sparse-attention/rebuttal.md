# Rebuttal

## Response to Novelty Concerns

The paper does not claim to invent hierarchical attention in general. Its more specific claim is that hierarchy can be used as a training-free replacement for the token-wise sparse indexer while preserving the same token-level top-k interface expected by Sparse MLA. That narrower systems contribution is supported by the method description and the operator-compatibility story in the main text.

## Response to Efficiency Concerns

The paper is careful to present the largest gains as kernel-level results rather than full end-to-end throughput claims. The kernel evidence on A100 at long context supports the statement that the indexing path itself becomes much cheaper. A fair limitation is that the paper does not yet fully validate full-stack serving gains under realistic production workloads.

## Response to Quality Concerns

The results on Needle-in-a-Haystack and LongBench are intended to show that HISA stays close to original DSA while clearly improving over a block-only baseline. This does not prove universal robustness, but it does support the narrower claim that two-stage hierarchical pruning preserves token-selection quality better than pure block sparsity in the tested settings.

## Response to Design Simplicity Concerns

Using mean-pooled block representatives is a deliberate simplicity choice to keep the method training-free and easy to integrate. The paper openly acknowledges the resulting information-loss risk and frames overlapping blocks, adaptive boundaries, and alternative pooling as future work rather than hiding the limitation.

## Remaining Weaknesses

1. End-to-end serving throughput is not fully demonstrated.
2. Evidence is still limited to the tested model families and benchmarks.
3. Coarse filtering can miss salient tokens when pooled block summaries are not expressive enough.

## Bottom Line

The paper supports a solid “drop-in indexer acceleration” claim, even if the stronger “production serving win” claim still needs broader systems validation.
