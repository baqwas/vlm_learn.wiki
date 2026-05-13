# Welcome to the vlm_learn wiki!
Welcome to the AI Data Integrity Pipeline

This repository hosts a suite of Local-First Python scripts designed for the high-fidelity auditing of image and video datasets using Vision-Language Models (**VLM**).
## Core Philosophy 
* **Privacy**: Data never leaves your local Ubuntu environment 
* **Cost**: Zero per-token API costs by running models locally 
* **Reliability**: Functional without internet connectivity 
## The Pipeline at a Glance 
* **Preparation**: Standardize datasets using `batch_resizer.py` 
* **Triage**: Automated filtering via `vegetable_evaluator.py` 
* **Human Validation**: Manual override with `quarantine_validator.py` 
* **Deep Auditing**: Interactive reasoning via `visual_quality_auditor.py` and `video_auditor.py` 
* **Spatial Analysis**: Precise labeling with `object_detector.py` 
## Intel Arc Explorations
* **[Environment](https://github.com/baqwas/vlm_learn/wiki/IntelArcEnvInit)**: Basic steps to prepare for self-paced exercises 
* **[OpenVINO](https://github.com/baqwas/vlm_learn/wiki/IntelArcAccelviaOpenVINO)**: Intel arc Acceleration via OpenVINO 
* **[Implementation](https://github.com/baqwas/vlm_learn/wiki/IntelArcMultiBackendImplementation)**: Intel Arc Multi-Backend Implementation

---

### ⚖️ License
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)  
© 2026 **ParkCircus Productions** • All rights reserved.