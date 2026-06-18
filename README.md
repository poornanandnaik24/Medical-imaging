# Medical Imaging: Automated Segmentation & Deep Learning Models

[![GitHub stars](https://img.shields.io/github/stars/poornanandnaik24/Medical-imaging.svg)](https://github.com/poornanandnaik24/Medical-imaging/stargazers)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)

## 📌 Project Overview
This repository contains deep learning frameworks and codebases dedicated to advanced medical image segmentation. The primary focus of this work lies in processing thoracic datasets, with specialized implementations for automated rib segmentation and other complex anatomical structures using state-of-the-art neural network architectures.

## 🧠 Key Architectures & Frameworks
This repository houses the implementation details, loss functions, and dataset split configurations for several custom deep learning networks, including:

* **ThoraxSegNet:** A specialized architecture designed for high-accuracy segmentation within thoracic imaging contexts.
* **ATRSNet:** Engineered specifically for the automated segmentation of rib structures from complex background anatomy.
* **DUGS-MT:** A robust framework for medical image analysis, handling multi-task or complex segmentation challenges in clinical datasets.

## 🛠️ Tech Stack
* **Deep Learning Frameworks:** PyTorch, TensorFlow (optimized for GPU/DGX server environments)
* **Medical Imaging Libraries:** MONAI, SimpleITK, nibabel (or your specific volumetric processing tools)
* **Languages:** Python
* **Deployment:** Linux-based GPU server configurations 

## 📂 Repository Structure
```text
📦 Medical-imaging
 ┣ 📂 architectures               # Source code for ThoraxSegNet, ATRSNet, DUGS-MT
 ┣ 📂 data_processing             # Scripts for dataset splitting and preprocessing thoracic scans
 ┣ 📂 utils                       # Custom loss functions and evaluation metrics
 ┣ 📜 train.py                    # Main training pipeline
 ┣ 📜 inference.py                # Model evaluation and prediction script
 ┣ 📜 requirements.txt            # Python dependencies
 ┗ 📜 README.md                   # Documentation
