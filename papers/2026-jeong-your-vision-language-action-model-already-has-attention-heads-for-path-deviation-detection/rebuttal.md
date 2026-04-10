# Rebuttal

## Response to Novelty Concerns

The paper does not merely visualize attention heads. Its stronger claim is that a very small subset of internal heads in a frozen VLA backbone can be repurposed as an online anomaly detector with near-zero additional computational overhead. That operational use of internal attention behavior is more specific than generic interpretability analysis and is supported by both validation-split metrics and system integration.

## Response to Performance Concerns

The detector is not presented as perfect, and the reported detection rate is not close to saturation. However, the paper shows consistent improvement over low-overhead rule-based baselines on both episode-level and step-level metrics, which supports the claim that internal cross-modal attention dynamics are a more informative signal than simple coordinate heuristics.

## Response to Real-World Utility Concerns

The work strengthens its practical relevance by integrating rollback into a deployed robotic system rather than stopping at detection alone. The paper also provides a lightweight RL controller and system-level deployment details on Jetson hardware, which helps support the claim of real-time viability.

## Response to Generalization Concerns

A fair limitation is that the current evidence is centered on a specific backbone and benchmark family. The paper supports usefulness in this setup, but wider generalization across VLA architectures remains future work rather than an already-proven result.

## Remaining Weaknesses

1. Detection coverage still leaves many anomalous episodes uncaught.
2. Recovery acts on physical state but does not necessarily repair the VLA model's internal reasoning state.
3. Broader backbone and task transfer evidence is still limited.

## Bottom Line

The paper credibly supports a training-free, internal-head-based anomaly detection story and shows that this signal can drive useful embodied recovery, even if broader generalization and tighter cognitive recovery remain open problems.
