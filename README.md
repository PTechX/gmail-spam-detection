
# Gmail Spam Detection Using Machine Learning

## Project Overview

This project focuses on classifying email messages as Spam or Ham (Not Spam) using Logistic Regression, a supervised machine learning algorithm.

The project demonstrates text preprocessing, feature extraction using TF-IDF, model training, evaluation, and prediction on new email messages.

## Objectives

- Develop a machine learning model for email spam classification.
- Convert text messages into numerical features.
- Apply Logistic Regression for binary classification.
- Evaluate model performance using classification metrics.
- Predict whether new messages are spam or legitimate.

## Technologies Used

- Python
- Pandas
- Scikit-learn
- TF-IDF Vectorizer
- Logistic Regression
- Jupyter Notebook

## Methodology

### 1. Data Collection
The project report identifies a labelled email dataset containing Spam and Ham messages.

### 2. Data Preprocessing
- Converted categorical labels into numerical values.
- Cleaned text by removing special characters and stop words.
- Applied lowercase transformation.

### 3. Feature Extraction
Used TF-IDF (Term Frequency-Inverse Document Frequency) to transform text messages into numerical features, selecting up to 3,000 features.

### 4. Model Building
- Split the data into training and testing sets (70:30).
- Trained a Logistic Regression classifier.

### 5. Model Evaluation
Used the following evaluation metrics:
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

### 6. Spam Prediction
Used the trained model to classify new email messages as Spam or Ham.

## Results

The project report states a reported accuracy of 95%.

Note: The code screenshots in the submitted report show a small illustrative dataset. This result should not be treated as validated performance on a full UCI email dataset.

## Project Documentation

The project report, including the methodology and code screenshots, is available here:

[Gmail Spam Detection Project Report](Gmail_Spam_Detection_Project_Report.pdf)

## Future Improvements

- Train and evaluate using a larger real-world email dataset.
- Compare Logistic Regression with Naive Bayes and Support Vector Machines.
- Improve model performance through feature engineering.
- Develop a simple web interface for spam prediction.

## Author

**Praveena Gorle**

GitHub: https://github.com/PTechX
