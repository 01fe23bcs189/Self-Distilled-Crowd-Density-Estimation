# Self-Distilled Real-Time Crowd Density Estimation

## Overview

This project proposes a real-time crowd density estimation framework using a self-distilled ResNet-50 architecture with an Exponential Moving Average (EMA) teacher. The model predicts density maps and crowd counts for dense and sparse scenes using the ShanghaiTech dataset.

---

## Features

- Self-Distillation
- ResNet-50 Backbone
- EMA Teacher
- Density Map Estimation
- Crowd Counting
- ShanghaiTech Part-A
- ShanghaiTech Part-B
- MAE Evaluation

---

## Dataset

ShanghaiTech Dataset

- Part-A (Dense Crowd)
- Part-B (Sparse Crowd)

---

## Architecture

- ResNet-50 Backbone
- EMA Teacher
- Density Regression Head
- Self-Distillation Loss

---

## Results

| Dataset | MAE |
|----------|-----|
| ShanghaiTech Part-A | 93.87 |
| ShanghaiTech Part-B | 15.05 |

---

## Visual Results

### MAE Trend

- Part A
- Part B

### Density Maps

Ground Truth vs Predicted Density Maps

---

## Technologies

- Python
- PyTorch
- NumPy
- OpenCV
- SciPy
- TorchVision
- Matplotlib

---

## Future Work

- Video Crowd Counting
- Edge Deployment
- Lightweight Attention Modules
- Model Quantization

---

## Author

Aishwarya Talikoti
