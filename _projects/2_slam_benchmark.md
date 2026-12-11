---
layout: page
title: SLAM robustness benchmark
description: Classical, Gaussian-splatting and foundation-model visual SLAM under controlled image and depth corruption
img: assets/img/projects/slam_robustness.png
importance: 2
category: research
---

**Question.** Visual SLAM systems from different families report similar accuracy on clean benchmarks. How do they fail when the camera image or depth is corrupted, and what does robustness cost in compute?

**What I built.** A reproducible harness that runs ORB-SLAM3 (classical), Photo-SLAM and GS-ICP SLAM (3D Gaussian Splatting) and MASt3R-SLAM (geometric foundation model) behind one adapter interface, each in a pinned container. Corruptions (noise, JPEG, defocus blur, depth noise, holes and quantization) are generated to disk with fixed seeds at five severities. Every cell is repeated 5–10 times, and crashes, lost tracking and partial trajectories are counted as outcomes rather than dropped.

{% include figure.liquid loading="eager" path="assets/img/projects/slam_robustness.png" title="Failure rates across corruptions and severities" class="img-fluid rounded z-depth-1" %}

**Findings so far (TUM RGB-D).**

- Defocus blur at severity 5 breaks feature-based tracking: ORB-SLAM3 and Photo-SLAM fail in 80–100% of runs, while depth-tracking GS-ICP keeps going.
- GS-ICP is fragile to depth corruption: depth quantization at severity 3 drives it to 100% failure at a 10 cm threshold where the other RGB-D systems are unaffected.
- Silent degradation: on one sequence, RGB noise degrades GS-ICP although its tracker uses depth only (18/40 noisy vs 4/40 clean runs above 10 cm, Fisher p = 0.0009), with no run crossing a coarse 0.5 m threshold.
- MASt3R-SLAM's partial runs come from one mechanism: a single low-match frame sends it into relocalisation, costing 50–87 consecutive frames.

**Code:** [github.com/1morshed1/slam-robustness-benchmark](https://github.com/1morshed1/slam-robustness-benchmark)
