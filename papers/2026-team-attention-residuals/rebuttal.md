# Rebuttal

## Response to Novelty Concerns

The paper is not merely another learned skip-connection variant. Its main contribution is to recast residual aggregation across depth as an attention problem, giving each layer input-dependent access to prior layer outputs rather than relying on fixed or static learned mixing. This is qualitatively different from residual schemes that only adjust scalar or matrix coefficients after training.

## Response to Efficiency Concerns

The paper explicitly acknowledges that Full AttnRes is expensive and therefore introduces Block AttnRes as the practical variant. The systems contribution is part of the paper's value, not an incidental optimization: the two-phase execution schedule, sharded prefilling, and communication-aware design are what make the method plausible at large scale. The claim should therefore be read as "a practical residual redesign," not "an equally cheap free upgrade."

## Response to Empirical Breadth Concerns

The evidence goes beyond one benchmark table. The paper includes scaling-law fits, large-scale pretraining on a 48B-total / 3B-activated model, downstream evaluation across reasoning, math, code, and Chinese benchmarks, plus ablations on query design, normalization, block size, and weight distributions. That said, the paper would be stronger with more non-Kimi baselines at large scale.

## What Is Well Supported

1. Standard PreNorm residuals produce depth-related magnitude and gradient pathologies in the authors' setup.
2. AttnRes improves validation loss relative to the baseline across the reported scaling-law sweep.
3. Block AttnRes retains most of Full AttnRes's gains while staying substantially more practical.
4. The learned depth-attention weights are structured rather than diffuse, which supports the paper's interpretation of selective information reuse.

## What Remains Less Resolved

1. Large-scale cross-backbone generalization is still not fully established.
2. The best practical block structure may depend on infrastructure choices more than the paper fully explores.
3. Affordability is improved, but the method is still more complex than standard residuals and may not be justified in every deployment setting.

## Bottom Line

If the reviewer concern is "is this just another residual tweak," the answer from the paper is no: it offers a more principled and more expressive depth-mixing mechanism. If the concern is "is the full idea deployable without approximation," the honest answer is also no, which is why the block formulation should be treated as the main practical contribution rather than a side note.

