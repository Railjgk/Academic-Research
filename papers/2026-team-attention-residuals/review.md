# Review

## Summary

The paper proposes Attention Residuals (AttnRes), a replacement for standard PreNorm residual accumulation in LLMs. Instead of summing prior layer outputs with fixed unit weights, each layer performs depth-wise attention over earlier representations. The paper then introduces Block AttnRes, which approximates the full mechanism with block-level summaries and execution optimizations so the approach remains feasible in large-scale training and inference.

## Main Contributions

1. It identifies a concrete failure mode of standard PreNorm residuals: hidden-state magnitude grows with depth and later layers must fight against increasingly diluted influence.
2. It proposes Full AttnRes, a clean formulation that reframes residual aggregation as content-dependent attention over prior layer outputs.
3. It introduces Block AttnRes plus a two-phase infrastructure design that keeps the mechanism practical at LLM scale.
4. It validates the method with scaling-law sweeps, large-scale pretraining on a Kimi Linear 48B model, benchmark evaluations, and mechanistic analyses of gradient and depth-attention behavior.

## Novelty

The paper's core novelty is turning residual aggregation across depth from a fixed recurrence into an attention problem. That is more specific and more meaningful than just adding another residual variant: the method gives each layer selective, input-dependent access to earlier representations, rather than learning a static mixing rule. The block version is also a real contribution, because without it the idea would be much harder to deploy at scale.

## Technical Idea

Full AttnRes replaces the standard residual update with softmax attention over previous layer outputs. Each layer has a learned query that scores earlier representations after normalization, producing a weighted aggregation over depth. Block AttnRes compresses preceding layers into block-level summaries and combines them with the current partial block, yielding a lower-memory approximation that still preserves selective depth routing. The paper then adds cache-aware communication and a two-phase schedule to make both training and inference affordable.

## Strengths

1. The paper attacks a foundational yet under-examined part of transformer design rather than only tuning attention kernels or optimizers.
2. The method is conceptually elegant: depth is treated analogously to sequence, which makes the proposed attention-over-depth interpretation feel principled.
3. The evaluation is broader than a single benchmark table. It includes scaling laws, downstream tasks, ablations, and mechanistic analysis.
4. The paper does a good job distinguishing the full idealized mechanism from the practical block-based implementation.
5. Gains are especially compelling on multi-step reasoning and coding benchmarks, which aligns with the claim that better depth-wise information reuse helps compositional tasks.

## Weaknesses

1. The strongest practical results rely on Block AttnRes, so the paper's cleanest formulation is not the one most readers would actually deploy.
2. The main large-scale comparison is tied to the Kimi Linear training recipe, which leaves some uncertainty about how robust the gains are across other backbone families and optimizer stacks.
3. The method improves residual routing, but it also introduces another mechanism whose benefits partly depend on systems-level engineering rather than architecture alone.
4. The paper argues that depth-wise attention is a better inductive bias, but cross-backbone validation is still limited.

## Questions and Concerns

1. How well do the reported gains transfer to standard dense-transformer backbones outside the Kimi Linear family?
2. Does the preferred block granularity remain stable across model scales and hardware regimes, or is it mostly an infrastructure-tuned choice?
3. How much of the downstream improvement comes from the architecture itself versus the interaction with the specific large-scale training recipe?
4. Could stronger input-dependent queries be worth the extra cost, given the ablation showing that projected queries improve loss further?

## Overall Assessment

This is a strong architecture paper with a clear idea, a plausible motivating diagnosis, and unusually well-rounded evidence. The most convincing part is that the paper does not stop at a conceptual residual variant: it pushes through to a block-based implementation that appears usable at scale and still preserves most of the gain. The main risk is generality rather than soundness. The method looks promising, but broader validation across other LLM backbones would make the claim much harder to dismiss.

