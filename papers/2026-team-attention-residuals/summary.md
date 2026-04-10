# Summary

Attention Residuals revisits a very basic design choice in modern LLMs: standard PreNorm residual connections add every previous layer's output with a fixed weight of 1. The paper argues that this leads to uncontrolled hidden-state growth with depth and progressively weakens the contribution of individual layers. Its proposed fix is to replace this uniform accumulation with a depth-wise attention mechanism, so each layer can selectively aggregate earlier representations instead of inheriting a rigid additive path.

The full formulation, Full AttnRes, attends over all previous layer outputs. To make that practical at large scale, the paper introduces Block AttnRes, which compresses prior depth into block-level summaries and combines this with a two-phase execution schedule and communication-aware implementation tricks. This lets the method act as a realistic drop-in residual replacement rather than a purely conceptual architecture variant.

The empirical story is strong on three fronts. First, scaling-law experiments show lower loss than the PreNorm baseline across compute scales, with Block AttnRes recovering most of Full AttnRes's gain. Second, on a 48B-total / 3B-activated Kimi Linear model trained on 1.4T tokens, the method improves nearly every downstream benchmark reported, with especially visible gains on harder reasoning tasks like GPQA-Diamond and Math. Third, the paper offers mechanistic analysis showing more uniform gradients, bounded output magnitudes, and interpretable learned depth-attention patterns.

The clearest novelty is not simply "using more skip connections," but using content-dependent softmax selection across depth while keeping the mechanism cheap enough to matter in large-scale pretraining. The main caveat is that the strongest practical version is Block AttnRes rather than the full formulation, so some of the paper's architectural elegance depends on compression and systems engineering to remain deployable.

