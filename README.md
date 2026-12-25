# Robots Know More Than They Use

**A Physical Self-Cognition Framework for Knowledge Activation and Internalization in Embodied Foundation Models**

Qibin Gu · December 2026 · Preprint

[Paper (PDF)](Robots-Know-More-Than-They-Use.pdf) · [Code release](#code-release) · [Results](#selected-results) · [Citation](#citation)

This is the official **PhysSelf-Knowledge** repository for the paper and its upcoming open-source implementation.

## Code release

**Code coming soon.** The implementation, setup instructions, and code license will be published here. To get notified, select **Watch → Custom → Releases** on this repository.

## Research question

How much of the physical information encoded in an embodied model actually guides the robot’s movements?

Building on [PhysSelf](https://arxiv.org/abs/2612.14455), this study extends physical self-cognition from a robot’s body to the model that generates its actions. The robot observes how the world responds to changes in physical conditions and how its own movements respond to interventions in the model.

- **Physical knowledge activation** uses these observations to identify and steer internal representations so that physical judgments influence actions.
- **Physical knowledge internalization** stores relationships observed through interaction in the model’s inference state for use on new problems after a restart.

## Selected results

Across six frozen models, the fraction of lever instruction pairs in which the robot correctly switched directions rose from 5.7% to 72.4%. On a physical SO-ARM101 running GR00T N1.7 on a Jetson Orin Nano, restored memory reduced mean endpoint error from 52.16% to 21.76% of the requested turn. Median inference latency per action chunk was 415.9 ms with restored memory and 417.7 ms for the original policy.

## Citation

To cite the [original preprint](https://github.com/BIGPAO123321/PhysSelf-Knowledge/blob/f311f19b8fbbb66dc3b75224308e6788fa5e5cb7/Robots-Know-More-Than-They-Use.pdf), use the following BibTeX entry.

```bibtex
@misc{gu2026robots,
  author = {Gu, Qibin},
  title  = {Robots Know More Than They Use: A Physical Self-Cognition Framework for Knowledge Activation and Internalization in Embodied Foundation Models},
  year   = {2026},
  note   = {Preprint},
  url    = {https://github.com/BIGPAO123321/PhysSelf-Knowledge/blob/f311f19b8fbbb66dc3b75224308e6788fa5e5cb7/Robots-Know-More-Than-They-Use.pdf}
}
```

## Manuscript

[SHA256SUMS](SHA256SUMS) contains the SHA-256 checksum of the paper PDF.

Copyright © 2026 Qibin Gu. All rights reserved.
