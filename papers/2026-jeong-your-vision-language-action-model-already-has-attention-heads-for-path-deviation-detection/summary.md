# Summary

This paper studies a safety-critical failure mode in Vision-Language-Action navigation: hallucination-induced path deviation. Instead of adding a separate critic or using expensive external models, the authors claim that a frozen VLA model already contains internal attention heads that reveal whether navigation is still properly grounded.

The core idea is to identify a tiny subset of attention heads, called Navigation Heads, whose behavior tracks the alignment between visual history and language instructions. The proposed detector monitors these heads online and flags anomalous trajectories without additional trainable parameters. Once a deviation is detected, the system bypasses the heavy VLA model and hands control to a lightweight RL rollback policy that returns the robot toward the last verified safe point.

Empirically, the paper combines three pieces of evidence: trajectory-phase labeling and head selection on VLN-CE R2R, comparison against rule-based deviation heuristics, and real-world deployment on a mobile robot. The paper reports that only three heads are sufficient for useful deviation detection, and that the RL rollback policy substantially outperforms classical local planners in the presented simulation setup.

The strongest contribution is the discovery-and-systems angle: using already-existing attention heads inside a frozen VLA model as a built-in anomaly detector. The main caveat is that the recovery mechanism still operates outside the VLA model's internal reasoning loop, so repeated cognitive failure modes may remain unless stronger replanning is added.
