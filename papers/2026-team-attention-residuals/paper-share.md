# Paper Share

## One-Sentence Takeaway

This paper replaces the fixed "add everything from previous layers" residual rule in PreNorm transformers with a depth-wise attention mechanism, then makes that idea practical at scale with a block-based approximation that improves training dynamics and downstream LLM performance.

## Why This Paper Matters

Most LLM papers optimize attention, kernels, data, or scaling recipes, but keep residual connections almost untouched. Attention Residuals argues that the residual path itself is a hidden bottleneck: if every layer output is always accumulated with weight 1, later layers become increasingly diluted. The paper's contribution is to make residual mixing across depth selective rather than uniform.

## Read These First

### 1. Method overview on page 1

![Attention Residuals overview](./assets/page-01-overview.png)

This page already contains the core story.

- Standard residuals perform uniform additive accumulation.
- Full AttnRes lets each layer attend over all previous layer outputs.
- Block AttnRes compresses depth into block summaries, making the mechanism practical.

If you only look at one figure, look at this one. It tells you that the paper is really about changing how information moves across depth, not about changing token-level self-attention.

### 2. Scaling laws and training recipe on page 9

![Scaling laws and main setup](./assets/page-09-scaling-and-main-results.png)

This page shows two important points.

- Block AttnRes stays close to Full AttnRes in validation loss.
- The largest experiment is not toy-scale: it uses the Kimi Linear 48B / 3B-activated setup and the 1.4T-token recipe.

The practical takeaway is that the block approximation is not just a convenient speed hack. It is the version that makes the idea matter at realistic training scale.

### 3. Training dynamics and benchmark gains on page 10

![Training dynamics and benchmarks](./assets/page-10-training-dynamics-and-benchmarks.png)

This is the most convincing empirical page in the paper.

- Validation loss stays lower throughout training.
- Output magnitude no longer grows as badly with depth.
- Gradient magnitudes become more uniform.
- The benchmark table shows gains across nearly every reported task.

The standout improvements are on harder reasoning-style evaluations such as GPQA-Diamond, Math, and HumanEval, which matches the paper's claim that selective depth reuse helps compositional reasoning.

### 4. Ablations on page 11

![Ablations](./assets/page-11-ablations.png)

This page explains why the method works instead of only showing that it works.

- Input-dependent mixing matters more than static mixing.
- Softmax works better than sigmoid.
- RMSNorm on keys matters.
- Block size trades off performance and practicality gracefully.

This is important because it separates the paper from simpler "add more skip connections" variants.

### 5. Learned weight patterns on page 13

![Learned depth attention patterns](./assets/page-13-attention-patterns.png)

These heatmaps are the interpretability payoff of the paper.

- Most layers still rely strongly on local predecessors.
- Some layers place meaningful weight on the embedding or distant earlier layers.
- Block AttnRes preserves the same overall structure, but with sharper decisions.

So the model is not discarding locality. It is learning selective long-range depth skips on top of a still-local backbone.

## Core Idea in Plain Language

Standard PreNorm residuals assume every previous layer should keep contributing equally. Attention Residuals says that assumption is too rigid. Instead, each layer should ask: which earlier representations are most useful for me right now? Full AttnRes answers that with softmax attention over previous layer outputs. Block AttnRes keeps the same spirit, but compresses older layers into block summaries so the mechanism is affordable.

## Main Contributions

1. It identifies PreNorm dilution as a concrete architectural issue in deep LLMs.
2. It proposes Full AttnRes, a depth-wise attention formulation for residual aggregation.
3. It introduces Block AttnRes and a two-phase execution design that make the method usable at scale.
4. It shows lower loss in scaling-law sweeps and broad gains on a large Kimi Linear training run.
5. It provides mechanistic evidence through magnitude, gradient, and learned-weight analysis.

## What Is Actually New

The novelty is not just "more connections across layers." Prior work already explored static or multi-stream residual variants. The real step forward here is content-dependent selection across depth using an attention-style mechanism, plus a practical systems design that preserves most of the gain in a scalable form.

## Main Results to Remember

1. Block AttnRes consistently improves over the baseline across the scaling-law sweep and is close to Full AttnRes.
2. At 5.6 PFLOP/s-days, the paper reports about a 1.25x compute advantage over the baseline from the fitted curves.
3. On the large 48B / 3B-activated model, AttnRes improves almost all reported downstream scores, especially GPQA-Diamond, Math, and HumanEval.
4. The method also makes training dynamics healthier by bounding activation growth and smoothing gradient distribution across depth.

## Caveats

1. The cleanest version, Full AttnRes, is not the one most users would deploy.
2. The large-scale evidence is tied mainly to the Kimi Linear family and recipe.
3. The method is more complex than standard residuals, so the benefit has to justify the added infrastructure work.

## If You Only Remember Three Things

1. This paper is about residual design, not token-level self-attention design.
2. Its key move is replacing fixed residual accumulation with selective attention over depth.
3. The practical contribution is Block AttnRes: most of the gain of the full method, but with a tractable systems story.

