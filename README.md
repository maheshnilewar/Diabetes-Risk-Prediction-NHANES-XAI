# Themed Research Project

## Author: Mahesh Nilewar   

[![Python Version](https://img.shields.io/badge/python-3.10-blue)](https://www.python.org/)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)

## Overview
This project predicts the risk of diabetes using the **NHANES** (National Health and Nutrition Examination Survey) dataset. The workflow combines machine learning models with **explainable AI (XAI)** techniques to provide interpretable insights into the factors influencing diabetes risk.  

The project is intended as a reference for researchers, data scientists, and healthcare analysts who want to understand predictive modeling and interpretability in healthcare.

---

## Problem Statement
Diabetes is a growing global health concern. Early identification of high-risk individuals allows for timely interventions, potentially preventing severe complications. This project aims to:
- Predict diabetes risk based on lifestyle, nutrition, and socioeconomic features.
- Provide interpretable explanations of predictions using SHAP values.
- Highlight key factors affecting diabetes risk at both population and individual levels.

---

## Data Source
The project uses the publicly available **NHANES dataset**:  
[https://www.cdc.gov/nchs/nhanes/index.htm](https://www.cdc.gov/nchs/nhanes/index.htm)  

> **Note:** Due to data size and privacy, raw data is not included in this repository. Please download the relevant NHANES datasets and place them in the `data/` folder as instructed in the notebooks.

---

## Methodology
The project follows a structured pipeline:

1. **Data Preprocessing**
   - Cleaning missing values
   - Encoding categorical features
   - Feature selection and scaling

2. **Model Training**
   - Classical ML models: Logistic Regression, Random Forest, XGBoost
   - Evaluation metrics: Accuracy, Recall, F1-score, ROC-AUC

3. **Explainable AI**
   - Feature importance analysis
   - SHAP summary and waterfall plots for global and local interpretability

4. **Analysis and Insights**
   - Identification of high-risk individuals
   - Socioeconomic trends and lifestyle impact on diabetes risk

---

## Repository Structure

## Structure
- `dataset/`: Preprocessed and cleaned data files  
- `notebooks/`: Two main Jupyter notebooks for analysis and modeling  
- `results/`: Figures and output plots used in the report  
- `requirements.txt`: Python dependencies

## Setup
```bash
pip install -r requirements.txt
```

