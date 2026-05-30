# SLE Prediction with Machine Learning

This project builds and compares machine learning models to classify **Systemic Lupus Erythematosus (SLE)** samples from publicly available gene expression data.

## Project Overview

- **Data source:** NCBI GEO dataset `GSE138458`
- **Goal:** Binary classification of SLE vs control samples
- **Main notebook:** `cse443_term.ipynb`
- **Platform:** Google Colab / Jupyter Notebook

The workflow includes data loading from GEO, preprocessing, class balancing, model training, and performance evaluation using confusion matrices, classification reports, and ROC-AUC.

## Pipeline Summary

1. Load GEO dataset using `GEOparse`
2. Extract expression matrix and metadata
3. Prepare labels and split into train/test sets
4. Standardize features with `StandardScaler`
5. Balance training data using `SMOTE`
6. Train multiple ML models
7. Compare results with AUC, precision, recall, and F1-score

## Models Compared

- Logistic Regression
- Random Forest
- XGBoost
- Neural Network (MLP)
- Dense Neural Network variant
- Naive Bayes
- Support Vector Machine (SVM)
- Decision Tree
- Logistic Regression with L1 (Lasso)

## Key Result

From the current notebook outputs, **XGBoost** achieved the highest AUC (about **0.911**), making it the top-performing model in this comparison.

## Run This Project

### Option 1: Open in Colab

Open `cse443_term.ipynb` directly in Google Colab and run all cells.

### Option 2: Run Locally

Install dependencies:

```bash
pip install GEOparse xgboost imbalanced-learn scikit-learn pandas numpy matplotlib seaborn
```

Then run the notebook in Jupyter.

## Repository Structure

```text
.
|-- cse443_term.ipynb
`-- README.md
```

## Notes

- This repository is intended for educational/research use.
- Results may vary slightly depending on library versions and random seeds.