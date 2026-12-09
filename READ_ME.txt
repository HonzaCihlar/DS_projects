CREDIT CARD DEFAULT PREDICTION
==============================

PROJECT OVERVIEW
This project explores the use of machine learning for credit card
default prediction. The objective is to identify high-risk observations
and distinguish the positive class from the negative class in a binary
classification setting.

MODEL AND METHODOLOGY
- Random Forest Classifier implemented using scikit-learn.
- Class imbalance addressed using class_weight="balanced_subsample".
- Hyperparameter tuning with RandomizedSearchCV and 5-fold stratified
  cross-validation.
- Tuned hyperparameters include the number of trees, maximum tree depth,
  minimum samples per leaf, and number of features considered per split.
- Average Precision (AP) is used as the hyperparameter selection metric.
- A scikit-learn Pipeline provides a consistent model interface.

MODEL EVALUATION AND DECISION THRESHOLD
The evaluation framework considers Average Precision, ROC-AUC, precision,
recall, F1-score, and the confusion matrix. The decision threshold can be
optimized on validation data or out-of-fold predictions to balance missed
positive cases against false positives. Final performance should be
assessed on an independent test set.

TECHNOLOGIES
Python, pandas, NumPy, scikit-learn, Jupyter Notebook, Git.

PROJECT GOAL
Build a reproducible classification workflow that addresses class imbalance,
optimizes model performance, and separates model training from final evaluation.