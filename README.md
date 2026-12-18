<div align="center">

# World Studio: Grounded Prompt-to-Physics with Explicit Human Checkpoints

### Accepted at *Designing the Human-Robot Boundary: From Human Guidance to Robot Autonomy in Real-World Deployment*
**IEEE-RAS International Conference on Humanoid Robots (Humanoids) 2026 — HRB Workshop**

[**Shashank Dev**](https://orcid.org/0009-0008-7568-4036)<sup>1</sup> [![ORCID](https://img.shields.io/badge/ORCID-0009--0008--7568--4036-A6CE39?style=flat-square&logo=orcid&logoColor=white)](https://orcid.org/0009-0008-7568-4036) &nbsp;&middot;&nbsp; **Hardit Singh**<sup>2</sup> &nbsp;&middot;&nbsp; **Jay Aditya**<sup>1</sup>

<sup>1</sup>Syntheta AI, India &nbsp;&nbsp;|&nbsp;&nbsp; <sup>2</sup>School of Mechanical Engineering, Purdue University, West Lafayette, IN, USA

[![Project Page](https://img.shields.io/badge/Project_Page-Live_Paper_View-0f4c81?style=for-the-badge&logo=googlechrome&logoColor=white)](https://sciencebanda09.github.io/world-studio/)
[![Paper PDF](https://img.shields.io/badge/Paper-Download_PDF-b31b1b?style=for-the-badge&logo=adobeacrobatreader&logoColor=white)](paper/World_Studio_Humanoids2026_HRB.pdf)
[![Decision](https://img.shields.io/badge/Decision-Accepted_(Avg_Rating_6.00)-2ea44f?style=for-the-badge)](assets/openreview_acceptance.png)
[![Google Scholar](https://img.shields.io/badge/Google_Scholar-Profile-4285F4?style=for-the-badge&logo=googlescholar&logoColor=white)](https://scholar.google.com/citations?user=eY7K5-sAAAAJ)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0008--7568--4036-A6CE39?style=for-the-badge&logo=orcid&logoColor=white)](https://orcid.org/0009-0008-7568-4036)

</div>

---

> **Workshop Selection:** Selected for presentation at **Designing the Human-Robot Boundary: From Human Guidance to Robot Autonomy in Real-World Deployment (IEEE-RAS Humanoids 2026 Workshop HRB)** — Submission **#11**, Decision: **Accept** (*Official Reviews: 6 / 6, Average Rating: **6.00**, Confidence: **3.00***).
>
> *Note: This repository hosts the accepted paper, visual overview, and citation metadata only (no source code is distributed here).*

<p align="center">
  <img src="assets/openreview_acceptance.png" alt="OpenReview Acceptance — Designing the Human-Robot Boundary (IEEE-RAS Humanoids 2026 Workshop HRB)" width="95%">
</p>

---

## System Overview

<p align="center">
  <img src="assets/world_studio_overview.png" alt="World Studio Interface Overview" width="100%">
</p>
<p align="center">
  <em><b>Figure 1.</b> World Studio interface during task execution: <b>(a)</b> Live tactile telemetry (16&times;16) and gripper force tracking, <b>(b)</b> Interactive MuJoCo 3D viewport (Franka Panda), and <b>(c)</b> Conversational prompt and scene specification dialogue.</em>
</p>

---

## Abstract

Reliable robot learning requires human oversight for specification, supervision, and recovery, yet simulation tools rarely treat these as first-class primitives. We present **World Studio**, compiling natural-language prompts into interactive simulations. To handle articulated manipulation alongside compliant objects, World Studio couples MuJoCo with a custom GPU-batched, differentiable Extended Position-Based Dynamics (XPBD) engine for cloth and $16 \times 16$ tactile arrays via kinematic collider coupling. Worlds are grounded in **2,595 verified models** (**637 articulated**) with automated settling checks (**89.2%** pass rate across 324 candidate worlds). Ambiguous prompts trigger clarifying dialogue rather than silent substitutions, checkpoints are revision-aware, and demonstrations export to LeRobot v3.0. For fast in-browser inspection, a **3.2M-parameter 3D memory world model** splats unprojected RGB-D geometry, achieving **27.0 dB** revisit PSNR at **47 ms/step** on CPU. Downstream policies trained on World Studio gated exports achieve an **86.0% success rate** across 100 held-out unseen environments, compared to **48.0%** when trained on uncurated rollouts. We evaluate the system on interactive folding, report consequence gating, and distill boundary design lessons.

---

## Architecture & Human-Robot Boundary Flow

```mermaid
flowchart LR
    P["Natural-Language Prompt"] --> G{"Catalogue Grounding (2,595 Verified Models)"}
    G -->|"Ambiguous / Out-of-Catalogue"| C["Human Checkpoint 1: Clarify or Reject (0% Silent Swap)"]
    C --> P
    G -->|"Grounded & Settling Check Passed (89.2%)"| S["Hybrid Co-Simulation"]

    subgraph Sim["Hybrid Rigid-Deformable Physics"]
        M["MuJoCo Rigid Kinematics (Franka Panda / Unitree G1)"] -->|"Kinematic SDF Colliders"| X["GPU-Batched PyTorch XPBD (Deformable Cloth & 16x16 Tactile @ 100 Hz)"]
    end

    S --> Sim
    Sim --> H["Human Checkpoint 2: Live Telemetry, Adjustable Autonomy & 3D Memory World Model (47 ms/step)"]
    H --> CG{"Consequence Promotion Gate (Risk Bound r + sigma <= 0.75)"}
    CG -->|"Tripped (e.g. Cloth Hem Slippage)"| R["Human Recovery Loop (Inspect Tactile, Adjust Grasp & Re-Rollout)"]
    R --> Sim
    CG -->|"Cleared & Revision-Verified"| E["Human Checkpoint 3: Authorized LeRobot v3.0 Dataset Export"]
    E --> D["Downstream Closed-Loop Policy (86.0% Success on 100 Unseen Worlds)"]
```

### Key Contributions

- **Grounded Prompt Compilation (*Clarify or Reject, Never Silently Swap*):** Compiles natural-language prompts into PBR/HDR interactive simulations backed by a verified catalogue of **2,595 physical models** (637 articulated). Across 324 evaluation prompts, 289 compiled directly into physically settled scenes (**89.2%**), 12 triggered clarifying dialogue for out-of-catalogue objects, and 23 ungroundable prompts were explicitly rejected (**0% false-asset substitution** by UUID construction). Follow-up prompts edit room themes or layouts live without resetting active sessions, while robot or difficulty changes rebuild the simulation and invalidate stale policies.
- **Hybrid Rigid–Deformable & Tactile Co-Simulation:** Couples **MuJoCo** articulated rigid dynamics (7-DoF Franka Panda, 23-DoF Unitree G1 humanoid) with a GPU-batched differentiable **XPBD** cloth and touch solver in PyTorch via one-way SDF collider coupling, streaming $16 \times 16$ differentiable fingertip pressure maps and normal forces at **100 Hz**.
- **In-Browser 3D Memory World Model & Revision-Aware Export:** *"Explore in imagination"* mode uses a **3.2M-parameter** point-memory model conditioned on camera deltas $\Delta T \in SE(3)$ with a feature-space ConvGRU, achieving **27.0 dB revisit PSNR** over 30 steps (vs. 22.0 dB memoryless) at **47 ms/step on CPU**. Verified demonstrations export synchronized video, proprioception, tactile arrays, and actions directly to **LeRobot v3.0**, with revision-aware checkpoint invalidation.
- **Offline-Validated Consequence Gating:** Vets candidate actions using a calibrated causal consequence model, tripping runtime guards when the upper confidence risk bound exceeds $\hat{r} + \sigma > r_{\max} = 0.75$ so operators can inspect tactile telemetry, adjust grasp depth/pre-load, and re-verify before authorizing dataset export.

---

## Quantitative Results

### Consequence Model Promotion Gates

| Consequence Model Gate | Threshold | Achieved |
| :--- | :---: | :---: |
| $\Delta\text{MSE}$ (scaled units) | $\le 0.25$ | **0.228** |
| Risk accuracy / recall | $\ge 0.72 \;/\; \ge 0.55$ | **0.874 / 0.810** |
| Positive-risk rate | $\in [0.01,\, 0.8]$ | **0.275** |

### Downstream Policy Evaluation (100 Held-Out Unseen Environments)

| Training Pipeline | Success Rate | Median Miss |
| :--- | :---: | :---: |
| Open-loop replay baseline | 14.0% | 0.184 m |
| Policy (without gating / raw rollouts) | 48.0% | 0.089 m |
| **Policy (with World Studio checkpoints & gates)** | **86.0%** | **0.031 m** |
| Scripted oracle (upper bound) | 92.0% | 0.018 m |

---

## Lessons for Designing Human-Robot Boundaries

1. **L1. Checkpoints over conventions:** Authority boundaries and promotion gates must be auditable system states rather than workflow conventions, preventing out-of-distribution deployment.
2. **L2. Negative results are first-class:** Reporting exact physical fold errors (e.g., lateral cloth hem slippage) calibrates operator trust better than masked scalar rewards and guides intervention straight to failure points.
3. **L3. Invalidation prevents silent failure:** Automatically invalidating checkpoints across robot or task-difficulty revisions eliminates drift and guarantees policies train on verified assets.
4. **L4. Adjustable autonomy balances workload:** Combining live physics controls, fast 3D world-model imagination, and gated policy rollouts lets operators titrate guidance without context switching.

---

## Paper

- **Download Accepted Paper (PDF):** [`paper/World_Studio_Humanoids2026_HRB.pdf`](paper/World_Studio_Humanoids2026_HRB.pdf)

---

## Citation

If you find this work useful in your research, please cite:

```bibtex
@inproceedings{dev2026worldstudio,
  title     = {World Studio: Grounded Prompt-to-Physics with Explicit Human Checkpoints},
  author    = {Dev, Shashank and Singh, Hardit and Aditya, Jay},
  booktitle = {Workshop on Designing the Human-Robot Boundary: From Human Guidance to Robot Autonomy in Real-World Deployment (HRB), IEEE-RAS International Conference on Humanoid Robots (Humanoids)},
  year      = {2026}
}
```

## Contact

For questions or correspondence regarding the paper, please contact **Shashank Dev** (`ctoshashank@synthetaai.com` · [Google Scholar](https://scholar.google.com/citations?user=eY7K5-sAAAAJ) · [ORCID: 0009-0008-7568-4036](https://orcid.org/0009-0008-7568-4036)).
