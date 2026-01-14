# Industrial Process Classification using Machine Learning

## Overview
This project applies machine learning techniques to classify industrial injection moulding process conditions based on production parameters.  
The goal is to detect deviations from normal operating behaviour and support data-driven process monitoring, reliability, and quality control.

The project emphasises model comparison, hyperparameter optimisation, and feature selection to achieve a balance between accuracy, robustness, and interpretability.

---

## Problem Statement
Injection moulding processes are sensitive to parameter variations that can result in quality defects or unstable production.  
This project formulates the task as a **multi-class classification problem**, predicting whether a production cycle operates under:

- Normal operating condition  
- Condition with increased switch-over position (+10%)  
- Condition with decreased switch-over position (−10%)

---

## Dataset
- Industrial process dataset with **12 production parameters**
- Target variable represents process condition classes
- Feature selection was applied to identify the most influential parameters

---

## Methodology
The following machine learning models were implemented and evaluated using **k-fold cross-validation**:

- Decision Tree (pre-pruning and post-pruning)
- Support Vector Machine (linear, polynomial, and RBF kernels)
- Random Forest
- AdaBoost

Key techniques used:
- GridSearchCV for hyperparameter tuning  
- Feature importance-based selection  
- Confusion matrix and accuracy-based evaluation  

---

## Results
- Feature reduction from **12 to 4 parameters** improved generalisation and reduced model complexity  
- Random Forest achieved the best overall performance after optimisation  
- Final model accuracy reached approximately **97%** using selected features  

---

## Repository Structure
