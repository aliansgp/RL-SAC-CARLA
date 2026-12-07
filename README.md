# Residual Sensor Fusion with Soft Actor-Critic (SAC) in CARLA

[![arXiv](https://img.shields.io/badge/arXiv-2312.16620-b31b1b.svg)](https://arxiv.org/abs/2312.16620)
[![ICRoM 2023](https://img.shields.io/badge/IEEE%20ICRoM-2023-00629B.svg)](#citation)
[![Stable-Baselines3](https://img.shields.io/badge/RL-Stable--Baselines3%20%7C%20Gymnasium-10B981.svg)](#)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

Extended fork of [`CMVS-Lab/SAC-Residual-Fusion-CARLA`](https://github.com/CMVS-Lab/SAC-Residual-Fusion-CARLA) implementing **Soft Actor-Critic (SAC)** autonomous driving in the **CARLA Simulator** (`Town01`) across three observation modalities using **Gymnasium** and **Stable-Baselines3**.

> **Follow-on Work:** This codebase served as the baseline for our NARX-based temporal sensor fusion framework in [**`SAC-NARX-Fusion-CARLA`**](https://github.com/aliansgp/SAC-NARX-Fusion-CARLA) (*RoboCup Symposium 2024*, Springer LNCS, `DOI: 10.1007/978-3-031-85859-8_19`).

---

## Key Additions in This Fork

- **Three Training Modalities:** Added environment configurations and training pipelines for:
  1. **Sensor-Only (`16`-dim state)** — waypoint/tracking state vectors
  2. **Camera-Only (`(3, 60, 160)` RGB)** — front-facing camera frames
  3. **Residual Sensor Fusion (Camera + Sensor)** — fused visual and tracking features
- **Gymnasium + Stable-Baselines3 Wrapper (`CARLA_GYM_ENV.py`):** Wraps `CarEnv` as `CARLA_G(gym.Env)` with continuous 2-DoF control (`Box(-1, 1, shape=(2,))` for steering & throttle/brake) compatible with `SAC`, `PPO`, and `DDPG`.
- **Evaluation & Checkpoints:** Added `evaluation.ipynb` for deterministic route rollout evaluation and included a trained sensor-only checkpoint (`Trained_models/SAC_model_sesnor_run_96.zip`).

---

## Architecture & Visual Perception

![overall-architecture](https://github.com/CMVS-Lab/SAC-Residual-Fusion-CARLA/assets/56114938/6cc9a1e6-847f-47a7-b128-eec5a02579eb)

### Front-Facing Camera Input (`60 × 160` RGB)

<img width="390" alt="Car Frame" src="https://github.com/aliansgp/RL-SAC-CARLA/assets/38432834/f037c14e-6502-4f1f-b128-eec5a02579eb">

---

## Repository Structure

```text
├── CARLA_GYM_ENV.py                        # Gymnasium wrapper (CARLA_G) + SB3 SAC rollout/training loop
├── carla_env.py                            # CARLA client (127.0.0.1:2000), sensors, route planner, reward
├── carla_config.py                         # Map (Town01), image dims (60x160 / 640x480), RL hyperparameters
├── navigation/                             # Global & modified local route planners
├── Trained_models/
│   └── SAC_model_sesnor_run_96.zip         # Pre-trained SB3 SAC sensor-only checkpoint
├── train.ipynb                             # Training notebook across observation modes
├── evaluation.ipynb                        # Deterministic policy evaluation notebook
└── LICENSE
```

---

## Quick Start

1. Start the **CARLA Simulator** (`Town01`, port `2000`).
2. Configure `WORKING_MODE` and `TRAIN_MODE` in `carla_config.py`.
3. Train or evaluate via:
   - `train.ipynb` (for **sensor-only**, **camera-only**, or **fusion** training)
   - `evaluation.ipynb` or `CARLA_GYM_ENV.py` (loads `Trained_models/SAC_model_sesnor_run_96.zip` for deterministic rollout)

---

## Citation

If you use the upstream Residual Sensor Fusion baseline:
```bibtex
@inproceedings{aghdasian2023autonomous,
  title        = {Autonomous Driving using Residual Sensor Fusion and Deep Reinforcement Learning},
  author       = {Aghdasian, Amin Jalal and Ardakani, Amirhossein Heydarian and Aqabakee, Kianoush and Abdollahi, Farzaneh},
  booktitle    = {2023 11th RSI International Conference on Robotics and Mechatronics (ICRoM)},
  pages        = {265--270},
  year         = {2023},
  organization = {IEEE}
}
```

If you use our follow-on **NARX Sensor Fusion** extension:
```bibtex
@inproceedings{abdollahian2025enhancing,
  title     = {Enhancing Autonomous Vehicle Control through Sensor Fusion, NARX-based Reinforcement Learning with Soft Actor-Critic (SAC) in CARLA Simulator},
  author    = {Abdollahian, Seyed Ali and Fazel, Sina and Rezaei Hadadi, Mohadeseh and Jalal Aghdasian, Amin and Sadeghnejad, Soroush},
  booktitle = {RoboCup 2024: Robot World Cup XXVII},
  publisher = {Springer},
  year      = {2025},
  doi       = {10.1007/978-3-031-85859-8_19}
}
```
