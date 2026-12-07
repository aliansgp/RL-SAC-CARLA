# Residual Sensor Fusion with Soft Actor-Critic (SAC) in CARLA

[![arXiv](https://img.shields.io/badge/arXiv-2312.16620-b31b1b.svg)](https://arxiv.org/abs/2312.16620)
[![ICRoM 2023](https://img.shields.io/badge/IEEE%20ICRoM-2023-00629B.svg)](#citation)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

Improved fork of [`CMVS-Lab/SAC-Residual-Fusion-CARLA`](https://github.com/CMVS-Lab/SAC-Residual-Fusion-CARLA) implementing **Residual Sensor Fusion with Soft Actor-Critic (SAC)** for autonomous driving in the **CARLA Simulator**.

> **Follow-on Research:** Extended with NARX temporal exogenous feedback in [**`SAC-NARX-Fusion-CARLA`**](https://github.com/aliansgp/SAC-NARX-Fusion-CARLA) (*RoboCup Symposium 2024*, Springer LNCS, `DOI: 10.1007/978-3-031-85859-8_19`).

---

## Architecture & Visual Perception

![overall-architecture](https://github.com/CMVS-Lab/SAC-Residual-Fusion-CARLA/assets/56114938/6cc9a1e6-847f-47a7-9b24-16c07e109df3)

### Front-Facing Camera Input

<img width="390" alt="Car Frame" src="https://github.com/aliansgp/RL-SAC-CARLA/assets/38432834/f037c14e-6502-4f1f-b128-eec5a02579eb">

---

## Repository Structure

```text
├── CARLA_GYM_ENV.py      # OpenAI Gym / Gymnasium environment wrapper
├── carla_env.py          # CARLA client, sensor streams, and reward computation
├── carla_config.py       # Simulation, sensor, and SAC hyperparameter configuration
├── navigation/           # Global and local route planning modules
├── Trained_models/       # Saved SAC model checkpoints
├── train.ipynb           # Training notebook
├── evaluation.ipynb      # Route evaluation notebook
└── LICENSE
```

---

## Citation

```bibtex
@inproceedings{aghdasian2023autonomous,
  title     = {Autonomous Driving using Residual Sensor Fusion and Deep Reinforcement Learning},
  author    = {Aghdasian, Amin Jalal and Ardakani, Amirhossein Heydarian and Aqabakee, Kianoush and Abdollahi, Farzaneh},
  booktitle = {2023 11th RSI International Conference on Robotics and Mechatronics (ICRoM)},
  pages     = {265--270},
  year      = {2023},
  organization = {IEEE}
}
```
