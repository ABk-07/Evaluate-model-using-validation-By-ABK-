# 🧪 Model Evaluation with Train/Test Split & Cross-Validation
## 📌 Project Overview
This project demonstrates how to train and evaluate a machine learning classification model using both:

A train/test split (80/20 ratio)

Cross-validation (5 folds)

The goal is to show how different validation strategies affect model performance and to interpret key metrics such as accuracy, confusion matrix, and classification report.

## ⚙️ Steps Implemented
1. Load and Prepare Data
Dataset: Iris (from sklearn.datasets)

Features (X) and target (y) separated

Basic preprocessing (none required for Iris)

2. Train/Test Split
Used train_test_split() with:

test_size=0.2

random_state=42 for reproducibility

3. Train a Classifier
Model: Decision Tree Classifier

Trained on the training set

4. Evaluate on Test Set
Predictions made on test data

Metrics printed:

Accuracy score

Confusion matrix

Classification report (precision, recall, F1-score)

5. Cross-Validation
Applied cross_val_score() with 5 folds

Compared mean CV score with single train/test accuracy

### 📊 Example Results
Accuracy (train/test split): ~0.97

Confusion Matrix: Shows correct classification for most test samples

Classification Report: High precision/recall across all Iris classes

Cross-Validation Mean Score: ~0.95

#### 👉 Interpretation: Both strategies show strong performance. Cross-validation provides a more reliable estimate of generalization compared to a single split.