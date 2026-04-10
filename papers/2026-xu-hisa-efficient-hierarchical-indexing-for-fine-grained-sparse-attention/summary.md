# Summary

HISA targets a practical weakness in token-level sparse attention: even when the downstream attention only uses a small token subset, the indexer still scans the entire prefix for each query, so the indexing path remains quadratic in sequence length. The paper proposes a training-free hierarchical replacement for the indexer that first scores pooled block representatives and then refines token selection only inside retained blocks.

The central appeal is interface preservation. HISA still outputs the same per-query token-level top-k indices consumed by Sparse MLA, so the method can replace the original DSA-style indexer without retraining, KV-cache redesign, or downstream operator changes. The reported benefit is mainly systems-oriented: up to 3.75x kernel-level speedup at 64K context, plus retrieval and LongBench quality close to the original DSA.

Empirically, the paper argues that the two-stage design is a better compromise than pure block sparsity. On Needle-in-a-Haystack, HISA remains close to DSA while degrading less than a block-only baseline. On LongBench, the reported averages are close to DSA on both DeepSeek-V3.2 and GLM-5, with GLM-5 average slightly higher for HISA in the paper's table.

The main caveat is that the strongest efficiency claim is kernel-level rather than full serving throughput, and the authors also acknowledge possible information loss when mean-pooled block summaries fail to capture salient tokens.
