# Model Evaluation - Breast Cancer Dataset
Machine learning model evaluation project using Logistic Regression on the Breast Cancer dataset, with 5-Fold Cross-Validation and Grid Search hyperparameter tuning.

## Project Overview

This project demonstrates **Machine Learning Model Evaluation** using the Breast Cancer dataset.

A **Logistic Regression** classifier is evaluated using **5-Fold Cross-Validation** and standard classification metrics. The project also uses **Grid Search** to find the best hyperparameter and evaluates the tuned model on the test dataset.

## Objective

The main objective is to understand how a machine learning classification model can be evaluated using cross-validation, classification metrics, and hyperparameter tuning.

## Dataset

The project uses the built-in **Breast Cancer dataset** available through Scikit-learn.

The dataset is loaded using:

```python
from sklearn.datasets import load_breast_cancer
```

The input features are created from the dataset's available feature names, while the target variable contains the classification labels.

## Machine Learning Algorithm

### Logistic Regression

Logistic Regression is used as the classification model.

The model is trained to classify the breast cancer observations into their respective target classes.

## Train-Test Split

The dataset is divided into:

* **80% Training Data**
* **20% Testing Data**

The split uses:

```python
random_state=42
```

## K-Fold Cross-Validation

The project uses **5-Fold Cross-Validation** to evaluate the Logistic Regression model.

The training data is divided into five folds. The model is trained and evaluated multiple times using different combinations of training and validation folds.

The accuracy score from each fold is recorded, and the mean accuracy is calculated.

## Model Evaluation Metrics

The model is evaluated on the test dataset using:

* Accuracy
* Precision
* Recall
* F1 Score
* Confusion Matrix
* Classification Report

These metrics provide different perspectives on the classification performance.

## Grid Search

The project uses **GridSearchCV** to tune the Logistic Regression hyperparameter `C`.

The following values are tested:

```python
C = [0.001, 0.01, 0.1, 1, 10, 100]
```

Grid Search uses **5-Fold Cross-Validation** to identify the best hyperparameter combination based on accuracy.

## Tuned Model

After finding the best value of `C`, a new Logistic Regression model is trained using the selected hyperparameter.

The tuned model is then evaluated on the test dataset.

## Model Comparison

The project compares:

### K-Fold Cross-Validation

* Mean Cross-Validation Accuracy
* Test Set Accuracy

### Grid Search

* Best Hyperparameter
* Test Set Accuracy of the Tuned Model

This comparison helps understand whether hyperparameter tuning improves the model's performance.

## Technologies Used

* Python
* NumPy
* Pandas
* Scikit-learn
* Jupyter Notebook

## Project Structure

```text
Model-Evaluation-Breast-Cancer/
│
├── Model Evaluation - Breast Cancer Dataset.ipynb
└── README.md
```

## How to Run the Project

### 1. Install Required Libraries

```bash
pip install numpy pandas scikit-learn jupyter
```

### 2. Open Jupyter Notebook

```bash
jupyter notebook
```

### 3. Open the Notebook

Open:

```text
Model Evaluation - Breast Cancer Dataset.ipynb
```

### 4. Run the Notebook

Run the cells from top to bottom.

No external CSV file is required for this project because the notebook loads the Breast Cancer dataset directly from Scikit-learn.

## Conclusion

This project demonstrates important model evaluation techniques for a classification problem.

It covers **Logistic Regression, 5-Fold Cross-Validation, classification metrics, confusion matrix, Grid Search, and hyperparameter tuning**.

The project provides practical experience in evaluating and improving machine learning model performance.

## Author

**Gowtham V**

## License

This project is intended for educational and portfolio purposes.
