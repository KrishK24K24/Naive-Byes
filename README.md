# Naive Bayes — GaussianNB notebook

A single Jupyter notebook demonstrating Gaussian Naive Bayes classification.

Files
- `GaussianNB.ipynb` — Notebook showing a complete Naive Bayes workflow.

What the notebook does — steps explained
1. Dataset load & exploration
   - Load a dataset (CSV or a built-in sklearn dataset).
   - Quick EDA: look at class distributions, feature statistics, and missing values.

2. Preprocessing
   - Handle missing values if present.
   - Encode categorical variables as needed.
   - Split into features (X) and target (y).

3. Train/test split
   - Use `train_test_split` to create train and test sets.

4. Training the classifier
   - Train a `sklearn.naive_bayes.GaussianNB` classifier on training data.

5. Evaluation
   - Evaluate using accuracy, confusion matrix, and classification report.
   - Optionally use cross-validation to measure generalization.

Quick run
1. Install dependencies:
   pip install numpy pandas scikit-learn matplotlib seaborn jupyter

2. Run:
   jupyter notebook
   # open GaussianNB.ipynb and execute cells

Notes
- GaussianNB assumes features are normally distributed. If features are non-Gaussian, consider alternative Naive Bayes variants or feature transformations.
- The notebook is designed to be read top-to-bottom — read the commentary cells for rationale behind each step.
