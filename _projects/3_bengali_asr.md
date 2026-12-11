---
layout: page
title: Bengali streaming ASR
description: Fine-tuning and evaluating a 0.6B streaming speech recognizer for Bangladeshi Bengali
importance: 3
category: research
---

**Goal.** Low-latency speech recognition for Bangladeshi Bengali, good enough to replace a hosted speech API in a real-time voice system.

**What I did.**

- Fine-tuned a 0.6B-parameter streaming ASR model on 4×A100 GPUs through a three-phase RNNT pipeline, with a differential learning-rate schedule and cache-aware attention-context settings.
- Designed a 2,048-piece Bengali SentencePiece tokenizer.
- Built the manifest, export and WER/CER evaluation pipeline, with regression tests that guard tokenizer weights and scoring.

**Result.** 19.3% WER. The model now runs in production as the speech front-end of a self-hosted speech-to-speech service.

**Tools.** NVIDIA NeMo, PyTorch, RNNT, SentencePiece.
