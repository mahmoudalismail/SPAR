# SPAR: Selective and Proactive RAG for Low-Latency Streaming SpeechLLMs

[![arXiv](https://img.shields.io/badge/arXiv-2612.35317-b31b1b.svg)](https://arxiv.org/abs/2612.35317)

**Mahmoud Al Ismail, Yangyang R. Xia**

[Paper](https://arxiv.org/abs/2612.35317) | [PDF](https://arxiv.org/pdf/2612.35317)

## Overview

<p align="center">
  <img src="assets/overview.png" alt="SPAR drafts and judges its own answer while the question is spoken, and answers without waiting for retrieval when the draft can be trusted." width="600">
</p>

SPAR fine-tunes a streaming speech language model to decide, while the user is still speaking, when to
search and whether to wait for the result.

- **Proactive:** retrieval starts as soon as the partial question is specific enough, before the user
  finishes speaking.
- **Selective:** model decides whether it can answer from its parametric knowledge to skip retrieval. This is done by
  drafting an answer, judging whether the draft can be trusted, and waiting for the retrieved passages
  only when the draft falls short.

On two spoken question answering datasets, SPAR matches streaming baselines that always retrieve, while
answering 19–34% of questions without waiting for retrieval. With 3 s of added search latency, it lowers
mean time to first token by up to 1.15 s.

## Code and models

Model weights and code are coming soon.

## Citation

```bibtex
@article{alismail2026spar,
  title   = {SPAR: Selective and Proactive RAG for Low-Latency Streaming SpeechLLMs},
  author  = {Al Ismail, Mahmoud and Xia, Yangyang R.},
  journal = {arXiv preprint arXiv:2612.35317},
  year    = {2026}
}
```
