# Motion-Language Alignment Without Paired Motion-Text Supervision

[![arXiv](https://img.shields.io/badge/arXiv-2612.06960-b31b1b.svg)](https://arxiv.org/abs/2612.06960)
[![Project Page](https://img.shields.io/badge/Project-Page-0b0d10.svg)](https://irajisamurai.github.io/vmla/)

**Kaname Yokoyama, Norimichi Ukita**
Toyota Technological Institute, Nagoya, Japan

<p align="center">
  <img src="assets/teaser.png" width="90%" alt="Conventional methods align motion and text with paired annotations; VMLA aligns motion to a frozen video-language model using only motion-video pairs.">
</p>

## Overview

**VMLA** (Video-mediated Motion–Language Alignment) learns motion–language embeddings **without any paired motion–text annotations**.
A motion encoder is trained to match a frozen video–language model through automatically constructed motion–video pairs,
and **Kinematic-to-Language Grounding (KLG)** adds supervision derived from skeletal kinematics to ground body-related spatial attributes
such as left/right and motion direction. A unified skeletal representation enables joint training on heterogeneous 2D and 3D motion datasets.

Without motion–text annotations, VMLA outperforms supervised models on three zero-shot retrieval and emotion classification benchmarks.

<p align="center">
  <img src="assets/method.png" width="95%" alt="Overview of VMLA: unified skeleton and motion encoder, video-mediated alignment with a Frozen-Teacher Bank, Kinematic-to-Language Grounding, and inference with CSLS.">
</p>

## Code

🚧 **Code and pretrained models are coming soon.** Watch this repository to get notified.

## Citation

```bibtex
@article{yokoyama2026motion,
  title   = {Motion-Language Alignment Without Paired Motion-Text Supervision},
  author  = {Yokoyama, Kaname and Ukita, Norimichi},
  journal = {arXiv preprint arXiv:2612.06960},
  year    = {2026}
}
```
