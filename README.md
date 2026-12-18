# PhyRes: Retargeting Humanoid Motion for the Controller, Not the Pose

**Keyu Ji** · BXI Robotics (`j9038239@gmail.com`)

- **Project Page & Supplementary Video**: [https://jkyovo.github.io/PhyRes/](https://jkyovo.github.io/PhyRes/)
- **Paper (PDF)**: [assets/PhyRes_Paper.pdf](assets/PhyRes_Paper.pdf)

![PhyRes Teaser](assets/fig1_teaser.png)

## Overview
A humanoid commanded into a perfectly balanced single-leg pose can still fall: the compliant whole-body controller that tracks the command never reaches it, but sags under gravity and carries the executed center of mass (CoM) off the stance foot. **PhyRes** learns a lightweight (+104k parameters) causal command-space residual that pre-compensates controller sag without retraining either the frozen kinematic retargeter or the downstream whole-body RL controller.

- Cuts walking foot slip by up to **59.5%** and severe (>1 cm) self-collisions by **>50x** while streaming at **>100 Hz** on a CPU.
- Transfers zero-shot across **three unseen RL controllers** (RGMT, SONIC, HoloMotion), **AMASS & LAFAN1**, and a **physical 29-DoF humanoid** (7/7 single-leg balance completions, 4/4 untethered).

## Citation
```bibtex
@article{ji2026phyres,
  author  = {Keyu Ji},
  title   = {PhyRes: Retargeting Humanoid Motion for the Controller, Not the Pose},
  journal = {arXiv preprint},
  year    = {2026}
}
```
