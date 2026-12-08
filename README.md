# A Scalable Hydrology-Informed Monitoring System for Early Detection of Slope Failures Using IoT and ML

## Overview

This research presents a hydrology-informed slope failure monitoring framework that integrates Internet of Things (IoT) technology and machine learning (ML) for early detection of slope instability. The study uses hydrological sensor measurements collected from controlled laboratory rainfall experiments to investigate the relationship between soil moisture, matric suction, and slope movement.

This repository contains **only Algorithms 1-3** of the published paper, focusing on the physical slope model and its hydrological dataset:

- Algorithm 1: Random Forest (RF)
- Algorithm 2: Long Short-Term Memory (LSTM)
- Algorithm 3: Support Vector Machine (SVM)

This repository includes the machine learning implementations, experimental results, and the balanced hydrological dataset associated with Algorithms 1–3 of the published paper.

## Dataset

The hydrological dataset was collected from a laboratory-scale physical slope model between December 2024 and July 2025. Soil moisture and matric suction measurements were obtained from ZENTRA Cloud, while tilt measurements were obtained from ThingSpeak and used to determine landslide severity labels.

The original 65,874 observations were preprocessed and balanced by randomly selecting 17,200 samples from each of the three classes: No Landslide, Small Landslide, and Medium Landslide. The final dataset contains **51,600 observations** and is available in the `dataset/` folder.

## Execution Environment

The machine learning models were originally developed and executed using Google Colaboratory (Google Colab). All three Jupyter notebooks (`.ipynb`) can be opened and run in [Google Colab](https://colab.research.google.com/). To execute a notebook, upload the Excel dataset to Colab or make it accessible through Google Drive, and specify its location in the blank `file_path` variable.

## Publication Details

- **Journal:** IEEE Access
- **Volume:** 14 (2026)
- **Pages:** 10735–10759
- **Publication Date:** January 16, 2026
- **DOI:** 10.1109/ACCESS.2026.3654856
- **Paper:** [Read the published article](https://doi.org/10.1109/ACCESS.2026.3654856)
