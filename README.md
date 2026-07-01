# Loan Approval Prediction Using Decision Tree Classifier

## Project Overview

This project develops a **Decision Tree Classification Model** to predict whether a loan application will be **Approved** or **Rejected** based on applicant information. The project demonstrates the complete machine learning workflow from data preprocessing to model evaluation and comparison using both **Gini Impurity** and **Entropy** criteria.

---

# Project Objective

The objective of this project is to build a machine learning model that assists banks in making faster and more consistent loan approval decisions. Instead of manually reviewing every application, the model learns from historical data and predicts whether a new loan application is likely to be approved.

---

# Business Problem

Banks receive a large number of loan applications every day. Evaluating each application manually requires significant time and effort.

By using Machine Learning, banks can:

* Reduce manual work.
* Improve decision consistency.
* Speed up the approval process.
* Minimize the risk of approving unsuitable applicants.

---

# Problem Type

* Machine Learning Type: Supervised Learning
* Algorithm: Decision Tree Classifier
* Task: Binary Classification

Target Variable:

**Loan_Status**

* Y = Loan Approved
* N = Loan Rejected

---

# Dataset Description

The dataset contains information about loan applicants.

Features include:

* Loan_ID
* Gender
* Married
* Dependents
* Education
* Self_Employed
* ApplicantIncome
* CoapplicantIncome
* LoanAmount
* Loan_Amount_Term
* Credit_History
* Property_Area
* Loan_Status

The target variable is **Loan_Status**.

---

# Libraries Used

* pandas
* numpy
* matplotlib
* seaborn
* scikit-learn

---

# Project Workflow

## Step 1: Import Required Libraries

The project begins by importing the required Python libraries.

Purpose:

* Data manipulation
* Data visualization
* Machine learning
* Model evaluation

---

## Step 2: Load Dataset

The dataset is loaded into a pandas DataFrame using:

* pd.read_csv()

Purpose:

To import the CSV file into Python for analysis.

---

## Step 3: Data Exploration

The following methods are used:

* head()
* tail()
* shape
* columns
* info()
* describe()

Purpose:

To understand:

* Number of rows
* Number of columns
* Data types
* Statistical summary
* Missing values

---

## Step 4: Data Cleaning

The dataset is cleaned before training.

The following operations are performed:

### Remove Unnecessary Column

The **Loan_ID** column is removed because it is only a unique identifier and does not help predict loan approval.

### Handle Missing Values

Categorical columns:

Missing values are replaced using the **Mode** (most frequent value).

Numerical columns:

Missing values are replaced using the **Median** because it is less affected by outliers than the mean.

### Duplicate Records

Duplicate rows are checked to ensure data quality.

Purpose:

To prepare a clean and complete dataset for machine learning.

---

## Step 5: Label Encoding

Decision Trees cannot process text values.

Categorical variables are converted into numerical values using **LabelEncoder**.

Example:

* Male → 1
* Female → 0

Purpose:

To convert categorical data into a numerical format that the Decision Tree algorithm can understand.

---

## Step 6: Exploratory Data Analysis (EDA)

EDA is performed to understand the data before training the model.

The following visualizations are created:

### Loan Status Distribution

A count plot is used to display the number of approved and rejected loans.

Purpose:

To determine whether the target variable is balanced.

---

### Histograms

Histograms display the distribution of numerical variables.

Purpose:

To understand the spread of numerical data.

---

### Correlation Heatmap

A heatmap is generated using the correlation matrix.

Purpose:

To identify relationships among numerical features.

---

### Boxplots

Boxplots are used to identify outliers.

Purpose:

To detect unusually high or low values.

---

## Step 7: Feature Selection

The dataset is divided into:

### Features (X)

All columns except Loan_Status.

### Target (y)

Loan_Status.

Purpose:

To separate input variables from the output variable.

---

## Step 8: Train-Test Split

The dataset is divided into:

* Training Data (80%)
* Testing Data (20%)

Parameters used:

* test_size = 0.20
* random_state = 42
* stratify = y

Purpose:

The training dataset is used to train the model, while the testing dataset evaluates how well the model performs on unseen data.

Using **stratify=y** ensures that both the training and testing datasets maintain the same proportion of approved and rejected loan applications as the original dataset.

---

## Step 9: Decision Tree Model Using Gini

A Decision Tree Classifier is created using the **Gini Impurity** criterion.

Purpose:

The algorithm selects the best feature for each split by minimizing impurity in the child nodes.

The model is trained using the training dataset.

---

## Step 10: Prediction Using Gini Model

The trained Gini model predicts loan approval for the testing dataset.

Purpose:

To generate predictions for unseen data.

---

## Step 11: Model Evaluation

The model is evaluated using the following metrics.

### Accuracy

Measures the percentage of correct predictions.

Formula:

Accuracy = Correct Predictions / Total Predictions

Higher accuracy indicates better predictive performance.

---

### Confusion Matrix

The confusion matrix summarizes prediction results into:

* True Positive (TP)
* True Negative (TN)
* False Positive (FP)
* False Negative (FN)

Purpose:

To analyze where the model makes correct and incorrect predictions.

---

### Classification Report

The classification report provides:

* Precision
* Recall
* F1-Score
* Support

Purpose:

To evaluate model performance for each class in more detail than accuracy alone.

---

## Step 12: Decision Tree Model Using Entropy

A second Decision Tree model is created using the **Entropy** criterion.

Entropy measures the amount of information gained after each split.

Purpose:

To compare Information Gain (Entropy) with Gini Impurity.

The Entropy model is trained using the same training dataset.

---

## Step 13: Prediction Using Entropy Model

The trained Entropy model predicts loan approval for the testing dataset.

Purpose:

To evaluate the performance of the Entropy-based Decision Tree.

---

## Step 14: Compare Model Accuracy

The final step compares the prediction accuracy of both models.

Models Compared:

* Decision Tree (Gini)
* Decision Tree (Entropy)

Purpose:

To determine which splitting criterion performs better on the loan prediction dataset.

In many practical datasets, both methods achieve similar performance, although one may slightly outperform the other depending on the data distribution.

---

# Concepts Covered

* Data Loading
* Data Exploration
* Missing Value Handling
* Duplicate Detection
* Label Encoding
* Exploratory Data Analysis (EDA)
* Feature Selection
* Train-Test Split
* Decision Tree Classifier
* Gini Impurity
* Entropy
* Model Prediction
* Accuracy Evaluation
* Confusion Matrix
* Classification Report
* Model Comparison

---

# Skills Demonstrated

* Data Preprocessing
* Exploratory Data Analysis
* Supervised Machine Learning
* Classification Algorithms
* Decision Tree Modeling
* Performance Evaluation
* Model Comparison

---

# Expected Outcome

After completing this project, you will be able to:

* Understand and preprocess real-world datasets.
* Handle missing values effectively.
* Encode categorical variables for machine learning.
* Build Decision Tree models using both Gini and Entropy criteria.
* Evaluate classification models using multiple performance metrics.
* Compare different Decision Tree splitting methods to identify the better-performing model.

---

# Project Motto

**"Build an interpretable machine learning model that transforms historical loan application data into reliable loan approval predictions, helping financial institutions make faster, consistent, and data-driven decisions through Decision Tree Classification."**
