# BreastCancer-ML-Models

Project Overview

This project implements and compares multiple Machine Learning classification models for Breast Cancer diagnosis using the well-known Breast Cancer Wisconsin dataset provided by scikit-learn.

The goal is to evaluate how different classical ML algorithms perform on the same dataset using consistent preprocessing and evaluation metrics.

# Problem Statement

Breast cancer diagnosis is a binary classification problem:

0 → Malignant

1 → Benign

Accurate classification is critical for early diagnosis and medical decision support systems.

# Dataset

Source: sklearn.datasets.load_breast_cancer

Samples: 569

Features: 30 numerical features

Target: Binary (Malignant / Benign)

The dataset is loaded directly from scikit-learn to ensure reliability and reproducibility.

# Data Preprocessing

To ensure fair comparison across models, the following preprocessing steps are applied:

Train/Test Split:

80% training

20% testing

Feature Scaling:

MinMaxScaler with range [0, 1]

Essential for distance-based and gradient-based models

MinMaxScaler(feature_range=(0,1))

## Models Implemented

The project evaluates a diverse set of ML algorithms:

Model	Description
Logistic Regression (LR)	Linear probabilistic classifier
Gaussian Naive Bayes (GNB)	Probabilistic model based on Bayes theorem
K-Nearest Neighbors (KNN)	Distance-based classifier
Support Vector Machine (SVM)	Margin-based classifier
Random Forest (RF)	Ensemble of decision trees
Artificial Neural Network (ANN)	Multi-layer perceptron

Each model is trained without aggressive hyperparameter tuning to keep the comparison fair and interpretable.

## Evaluation Metrics

Model performance is evaluated using standard classification metrics:

Accuracy – Overall correctness

Precision – Reliability of positive predictions

Recall – Ability to detect positive cases

A reusable evaluation function is implemented:

accuracy_score
precision_score
recall_score


This ensures consistent evaluation across all models.

## Visualization

A bar chart is generated to compare training accuracy across all models:

Helps identify:

Model performance differences

Potential overfitting

General trends in learning behavior

plt.bar(models, accuracies)
plt.grid()
plt.show()

## Experimental Design Philosophy

Same dataset

Same preprocessing

Same evaluation metrics
→ Only the model changes

This isolates the effect of each algorithm and enables fair comparison.

## Key Observations

Tree-based and ensemble models tend to achieve high accuracy.

Distance-based models are sensitive to feature scaling.

Neural networks require careful tuning to outperform classical models.

Simpler models can still be highly effective on structured medical data.

## What I Learned

Practical comparison of classical ML algorithms

Importance of proper feature scaling

Trade-offs between model complexity and interpretability

How evaluation metrics reflect different aspects of performance

## Project Structure
Breast-Cancer-ML-Models/
│
├── main.py
├── README.md
└── requirements.txt

## Technologies Used

Python

Scikit-learn

Matplotlib

NumPy

## Future Improvements

Add cross-validation

Include ROC-AUC analysis

Hyperparameter tuning with GridSearchCV

Confusion matrix visualization

Separate training and evaluation scripts

# Author

Nisar Ahmad Zamani
Machine Learning & AI Enthusiast


