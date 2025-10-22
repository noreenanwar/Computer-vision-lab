# Computer Vision Labs 🚀
Hands-on labs, mini-lectures, and project scaffolds for Computer Vision (UG/Grad).  
**Stack:** Python • PyTorch • OpenCV • Jupyter • Reproducible pipelines

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](#license)
[![Python](https://img.shields.io/badge/python-3.9%2B-informational)]()
[![CI](https://img.shields.io/github/actions/workflow/status/<USER>/<REPO>/ci.yml?branch=main)]()
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/<USER>/<REPO>/tree/main)

> **Instructor:** Noreen Anwar • **Focus:** lecture + lab, short check-offs, reproducible reports.  
> **Topics:** image basics → CNNs → detection (YOLO/DETR/OVD) → transformers → video (temporal).

---

## 1) Course Map
- **Lab 01 — Image Basics:** I/O, color spaces, convolution, edges  
- **Lab 02 — Detection (YOLO/DETR/OVD):** boxes, mAP/IoU, data hygiene  
- **Lab 03 — Transformers for Vision:** attention, queries, DETR-style heads  
- **Lab 04 — Video/Temporal:** tracking, temporal stability, simple memory  
- **Project — Open-ended:** dataset choice, baseline → ablation → report

> Add your actual lab names and links below.

---

## 2) Quick Start
### Option A — Conda (recommended)
```bash
conda env create -f env/environment.yml
conda activate cvlab
jupyter lab
