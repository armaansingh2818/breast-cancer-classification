# Breast Tumour Classification Using Logistic Regression

## Overview

This project investigates the application of logistic regression to classify breast tumours as benign or malignant using diagnostic characteristics. Using the Wisconsin Diagnostic Breast Cancer dataset, the analysis explores relationships between tumour measurements and diagnostic classification, with an emphasis on statistical modelling, predictor evaluation, and model interpretation.

The project was completed as part of graduate-level data science coursework at the University of Calgary.

## Research Objectives

- Explore differences in diagnostic tumour characteristics between benign and malignant cases.
- Investigate the relationship between tumour measurements and diagnostic classification.
- Develop logistic regression models to distinguish between benign and malignant tumours.
- Evaluate model fit, predictor relationships, and classification performance.

## Dataset

The analysis uses the Wisconsin Diagnostic Breast Cancer dataset, which contains measurements computed from digitized images of fine needle aspirates (FNA) of breast masses.

Tumour characteristics include:
- Radius
- Texture
- Perimeter
- Area
- Smoothness
- Compactness
- Concavity
- Symmetry
- Fractal dimension

These characteristics are represented through mean, standard error, and worst-case measurements.

## Methods

The project uses R for data preparation, exploratory analysis, statistical modelling, and visualization.

Analytical methods include:

- Exploratory data analysis and descriptive statistics
- Correlation analysis and multicollinearity assessment
- Binary logistic regression
- Variance Inflation Factor (VIF)
- Likelihood ratio tests and Akaike Information Criterion (AIC)
- Receiver Operating Characteristic (ROC) curves and Area Under the Curve (AUC)

*Note: This README describes the methods currently explored in the project. The analytical workflow and model evaluation are being refined.*

## Repository Structure

```text
breast-cancer-classification/
├── README.md
├── scripts/
│   └── [R Markdown analysis files]
├── docs/
│   ├── Project_Proposal.pdf
│   ├── Final_Report.pdf
│   └── Final_Presentation.pdf
└── figures/
    └── [Analysis visualizations]
```

## Tools & Technologies

- **Language:** R
- **Statistical Modelling:** Logistic Regression
- **Data Analysis:** dplyr, tidyverse
- **Visualization:** ggplot2
- **Model Evaluation:** pROC, car

## Project Status

In progress. The original analysis is being reorganized to improve reproducibility, model diagnostics, predictor selection, and evaluation.

## Limitations

This project uses a benchmark diagnostic dataset and should not be interpreted as a clinically validated diagnostic system. Findings are limited to the available observations and variables.

## Author

Armaan Singh  
Master of Data Science and Analytics  
University of Calgary

[GitHub Profile](https://github.com/armaansingh2818)
