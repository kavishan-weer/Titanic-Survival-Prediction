# Titanic Survival Prediction Project

## Overview
This project explores survival prediction on the Titanic dataset using various machine learning approaches. It consists of three Jupyter notebooks that handle data preparation, from-scratch model implementations, and library-based models.

## Prerequisites
- Python 3.8 or higher
- Jupyter Notebook or JupyterLab installed
- The Titanic dataset file: `Titanic-Dataset.csv` (download from [Kaggle](https://www.kaggle.com/datasets/yasserh/titanic-dataset))

## Required Packages and Versions
Install the following packages using pip. Specific versions are recommended for compatibility:

- pandas==2.0.3
- numpy==1.24.4
- scikit-learn==1.3.0
- matplotlib==3.7.2
- seaborn==0.12.2

## Execution Instructions

1. Launch Jupyter Notebook

2. Run the notebooks in this order for a complete workflow:
   - **A_minimal_prep_and_split.ipynb**: Handles data loading, preprocessing, feature selection, imputation, encoding, and splitting into train/test sets.
   - **B_from_scratch_models.ipynb**: Implements logistic regression and evaluation metrics from scratch, including custom ROC curve and confusion matrix.
   - **C_library_models.ipynb**: Uses scikit-learn libraries to implement and compare models like Logistic Regression, Random Forest, AdaBoost, Gradient Boosting, and HistGradient Boosting. Includes performance metrics and visualizations.

3. Each notebook can be run independently, but ensure the dataset file is present in the directory.

## Additional Notes
- The notebooks include code for data exploration, model training, and evaluation.
- For visualization cells (e.g., plots), ensure matplotlib and seaborn are properly installed.
