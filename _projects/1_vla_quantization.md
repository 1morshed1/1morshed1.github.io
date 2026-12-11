---
layout: page
title: Quantized VLA policies
description: When does post-training quantization make a vision-language-action policy faster, and can closed-loop evaluation tell if it hurts?
importance: 1
category: research
---

**Question.** Quantization is the standard way to fit a 7B vision-language-action (VLA) policy onto robot hardware. Does it actually make an autoregressive VLA faster, and is closed-loop simulation precise enough to detect whether it costs task success?

**Setup.** OpenVLA-7B on LIBERO, my single-GPU reproduction of the released LoRA recipe. Seven precision configurations under up to three execution modes (eager PyTorch, CUDA graphs, and `torch.compile` inside a graph), on a frozen, paired 500-episode protocol, measuring success, latency, energy and memory per action.

**Findings.**

- **Execution mode flips the result.** In eager PyTorch, AWQ int4 runs at 0.45× the speed of bf16. Compiled and graphed, it is **1.56× faster with 1.49× less energy and 2.3× less memory** than an equally optimized bf16 baseline.
- FP8 W8A8 matches AWQ's speed with 1.63× less energy; at a 5 Hz control rate the savings shrink to 1.21–1.35×.
- **No precision changes success detectably** on any of the four LIBERO suites. Pooled over 2,000 paired episodes, AWQ excludes a loss larger than 1.8 points.
- **Closed-loop evaluation has a noise floor.** The same weights served through a different kernel path produce 60–80% of the per-episode discordance of independent draws, so a fixed initial state pins down only a fifth to a third of the outcome variance.
- A pilot finds that acting on observations two control steps old cuts success from 75% to 10%.

**Tools.** OpenVLA, LIBERO, AWQ, FP8, bitsandbytes, CUDA graphs, `torch.compile`, PyTorch.

Paper under review; code will be released after review.
