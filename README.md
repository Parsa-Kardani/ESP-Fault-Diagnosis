# ESP Fault Diagnosis

## Overview

This repository presents the computational methods developed for vibration-based fault diagnosis of Electrical Submersible Pumps (ESPs), combining physics-based modeling, spectral feature extraction, machine learning, and deep learning.

The Jeffcott rotor model is employed to investigate the vibration characteristics of different mechanical faults and guide the extraction of physically meaningful features from vibration spectra.

## Fault Classification

The following five operating conditions are considered:

- Normal
- Unbalance
- Misalignment
- Rubbing
- Faulty Sensor

## Methodology

Three classification approaches are investigated:

- Random Forest (RF)
- Rule-Based Random Forest (RF + Rule)
- Hybrid Convolutional Neural Network and Random Forest (CNN-RF)

Model performance is evaluated using the Leave-One-Pump-Out (LOPO) cross-validation strategy to assess generalization to unseen pumps.

## Repository Structure

| Notebook | Description |
|----------|-------------|
| 01_Physical_Model.ipynb | Jeffcott rotor modeling, numerical integration, and fault simulation |
| 02_Feature_Extraction.ipynb | Frequency-axis correction and extraction of 16 physical features |
| 03_Random_Forest.ipynb | Random Forest classification and hyperparameter selection |
| 04_Rule_Based_RF.ipynb | Integration of a misalignment detection rule with Random Forest |
| 05_CNN_RF.ipynb | CNN-based feature extraction and Random Forest classification |

## Dataset

The experimental vibration data used in this study are obtained from the publicly available ESPset dataset, comprising 6,032 vibration records collected from 11 ESPs.

### Dataset Reference

Varejão, F. M., Mello, L. H. S., Ribeiro, M. P., 
Oliveira-Santos, T., & Rodrigues, A. L. (2024).

An open source experimental framework and public dataset for
vibration-based fault diagnosis of electrical submersible pumps
used on offshore oil exploration.

*Knowledge-Based Systems*, 288, 111452.

DOI: 10.1016/j.knosys.2024.111452

## Software and Libraries

- Python
- NumPy
- Scikit-learn
- PyTorch

## Author

Parsa Kardani
