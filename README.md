<div align="center">

# PhyRes: Retargeting Humanoid Motion for the Controller, Not the Pose

**Keyu Ji** · BXI Robotics

[![Project Page](https://img.shields.io/badge/Project_Page-PhyRes-0f766e?style=flat-square&logo=googlechrome&logoColor=white)](https://jkyovo.github.io/PhyRes/)
[![arXiv](https://img.shields.io/badge/arXiv-2612.30626-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.30626)
[![Paper PDF](https://img.shields.io/badge/Paper-PDF-1f2937?style=flat-square&logo=adobeacrobatreader&logoColor=white)](https://arxiv.org/pdf/2612.30626)

<br>

<img src="assets/fig1_teaser.png" alt="PhyRes: Simulation and Zero-Shot Hardware Comparison" width="100%">

*Kinematic feasibility is not executability. Under compliant whole-body RL controllers, kinematically centered commands sag off the stance foot (red), whereas PhyRes pre-compensates gravity sag to keep the executed CoM inside support (green) and transfers zero-shot to physical hardware.*

</div>

---

## TL;DR

A humanoid commanded into a perfectly balanced single-leg pose can still fall: a compliant whole-body controller never reaches the commanded pose, but **sags under gravity** and carries the executed center of mass (CoM) off the stance foot.

**PhyRes** learns a lightweight (**+104k parameters**) causal command-space residual on top of a frozen kinematic retargeter—leaving both the kinematic prior and the downstream RL tracking controller **completely untouched**:
- **Stage 1 (Balance & Contact):** Backpropagates closed-loop CoM and contact losses through a frozen controller world model whose zero-order bias is periodically re-anchored to MuJoCo rollouts.
- **Stage 2 (Self-Collision):** Freezes balance weights and resolves self-collisions via sparse per-joint gain tuning (58 parameters).

---

## Key Highlights

| Pillar | Result | Summary |
| :--- | :--- | :--- |
| **CoM Balance** | **&minus;82% overhang** (sim) · **7/7** (hardware) | Pre-compensates gravity sag (`9.56 → 1.70 cm` on Hard-33; `7/7` SONIC Balance 1 trials with `4/4` untethered) |
| **Foot Slip** | **&minus;59.5% walking slip** | Lowest walking slip across simulation suites while preserving flat stance-sole contact |
| **Self-Collision** | **&gt;50&times; fewer** severe penetrations | Cuts severe (`>1 cm`) self-collision frames by `99.3%` without degrading balance |
| **Motion Fidelity & Speed** | **&gt;100 Hz on CPU** | Preserves human end-effector fidelity with `+104k` parameters; matches/outperforms offline SQP (`ROTO`) |
| **Zero-Shot Transfer** | **3 unseen controllers · 2 datasets · real robot** | Transfers zero-shot to **RGMT**, **SONIC**, **HoloMotion**, **AMASS**, **LAFAN1**, and a physical 29-DoF humanoid |

---

## Video & Project Page

Watch the full 1080p supplementary video (six MuJoCo simulation comparisons + 18 zero-shot hardware trials under unseen RGMT and SONIC controllers) on the **[Project Page](https://jkyovo.github.io/PhyRes/)**.

---

## Citation

If you find this work useful in your research, please consider citing:

```bibtex
@article{ji2026phyres,
  author  = {Keyu Ji},
  title   = {PhyRes: Retargeting Humanoid Motion for the Controller, Not the Pose},
  journal = {arXiv preprint arXiv:2612.30626},
  year    = {2026}
}
```

## Contact

Keyu Ji · BXI Robotics · [j9038239@gmail.com](mailto:j9038239@gmail.com)
