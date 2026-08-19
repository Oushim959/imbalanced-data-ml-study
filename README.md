# Imbalanced Data ML Study

> Comparative machine learning analysis exploring CNNs, Logistic Regression, and SVMs on imbalanced datasets.

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Jupyter](https://img.shields.io/badge/Notebooks-Jupyter-orange)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-green)
![Status](https://img.shields.io/badge/Status-Completed-orange)
![License](https://img.shields.io/badge/License-MIT-blue)

---

## Overview

The AI-305 Machine Learning Analysis project explores multiple machine learning architectures and algorithms to solve a complex classification problem.

The system evaluates Deep Learning (CNN) alongside traditional ML algorithms (Logistic Regression, SVM) and heavily emphasizes data preprocessing and balancing techniques.

The primary focus of this research is **handling data imbalances via SMOTE and evaluating comparative model performance**.

Detailed methodologies, tuning processes, and final results are documented in an extensive academic report.

---

## Features

### Multiple Model Architectures

- Deep Learning Convolutional Neural Networks (CNN)
- Logistic Regression classifiers
- Support Vector Machine (SVM) models

---

### Advanced Data Handling

- Synthetic Minority Over-sampling Technique (SMOTE)
- Extensive data cleaning and normalization
- Robust feature engineering pipelines

---

### Comparative Evaluation

- Head-to-head accuracy comparisons
- Precision, recall, and F1-score analysis
- Detailed academic reporting

---

## Current Project Scope

Current capabilities include

- Executable Jupyter notebooks for all models
- End-to-end preprocessing pipelines
- Finalized comprehensive analytical report (`AI-305 PROJECT REPORT.docx`)

---

## Technology Stack

### Core Data Science

- Python
- Jupyter Notebooks
- `pandas` & `numpy`

### Machine Learning

- `scikit-learn`
- `imbalanced-learn` (SMOTE)
- Deep Learning frameworks (TensorFlow/PyTorch)

---

## Project Workflow

```
Raw Classification Dataset
        │
        ▼
Data Preprocessing & Cleaning
        │
        ▼
Apply SMOTE (Imbalance Handling)
        │
        ▼
Split Data (Train/Test)
        │
        ├──► Train CNN Model
        ├──► Train Logistic Regression
        └──► Train SVM Model
                   │
                   ▼
Evaluate & Compare Metrics
                   │
                   ▼
Final Academic Report
```

---

## Design Philosophy

This project prioritizes rigorous data preparation and balanced evaluation over blindly deploying complex models.

SMOTE is strictly applied only to training datasets to prevent data leakage and ensure authentic validation metrics.

---

## Setup and Installation

1. Ensure you have **Python 3.x** installed.
2. Clone this repository.
3. Install dependencies:
   ```bash
   pip install jupyter pandas numpy scikit-learn imbalanced-learn matplotlib seaborn
   ```
4. Run Jupyter Notebook:
   ```bash
   jupyter notebook
   ```

---

## Contributing

Contributions, issues, and feature requests are welcome.

Please open an issue before submitting major changes.

---

## Disclaimer

This repository contains academic coursework. The models trained herein are for educational analysis and benchmarking purposes.

---

## License

MIT License
