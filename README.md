# Customer Churn Prediction Using Logistic Regression

## Overview

Customer Churn Prediction is a Machine Learning project designed to identify customers who are likely to discontinue their services with a telecommunications company.

The project uses the Telco Customer Churn dataset and applies a Logistic Regression classification model to analyze customer information and predict churn behavior.

## Project Information

| Category | Details |
|---|---|
| Project Title | Customer Classification |
| Domain | Machine Learning |
| Problem Type | Binary Classification |
| Algorithm | Logistic Regression |
| Programming Language | Python |
| Dataset | Telco Customer Churn |
| Deadline | 17 December 2026 |

## Dataset

The dataset is sourced from Kaggle:

[Telco Customer Churn Dataset](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)

It contains customer demographics, account information, subscribed services, and billing details.

**Key Features:**
- Customer Tenure
- Monthly Charges
- Total Charges
- Contract Type
- Internet Service
- Payment Method
- Customer Churn

**Target Variable:** `Churn`

## Objectives

- Load and explore the customer dataset.
- Identify relevant features for classification.
- Select Churn as the target variable.
- Preprocess categorical variables.
- Build a Logistic Regression model.
- Predict customer churn.
- Evaluate model performance using accuracy.

## Technologies & Libraries

- **Python** – Model development and implementation.
- **Pandas** – Data manipulation and analysis.
- **Scikit-learn** – Data preprocessing, model training, and evaluation.
- **Jupyter Notebook** – Interactive development environment.
- **Visual Studio Code** – Code editing and execution.

## Methodology

1. **Data Loading:** Import the Telco Customer Churn dataset using Pandas.
2. **Feature Selection:** Select relevant customer attributes, including tenure and monthly charges.
3. **Target Selection:** Define the Churn column as the target variable.
4. **Data Preprocessing:** Handle categorical variables and prepare the dataset for model training.
5. **Model Training:** Train the Logistic Regression classifier using Scikit-learn.
6. **Prediction:** Generate predictions for customer churn.
7. **Evaluation:** Calculate the model's accuracy to measure classification performance.

## Model

### Logistic Regression

Logistic Regression is a supervised machine learning algorithm used for binary classification.

In this project, the model classifies customers into two categories:

- **Churn (Yes):** Customers likely to leave the company.
- **Churn (No):** Customers likely to continue the service.

## Installation & Execution

Install the required dependencies:

```bash
pip install pandas scikit-learn
```

Clone the repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Navigate to the project directory:

```bash
cd Customer-Classification
```

Open the Jupyter Notebook in Visual Studio Code and execute the cells sequentially.

## Project Structure

```text
Customer-Classification/
│
├── Customer_Classification.ipynb
├── WA_Fn-UseC_-Telco-Customer-Churn.csv
└── README.md
```

## Evaluation Metric

**Accuracy Score:** Measures the proportion of correctly classified customer records out of the total evaluated records.

The actual model accuracy will be reported after model training and testing.

## Expected Outcome

The project aims to develop a classification model capable of identifying potential customer churn based on relevant customer attributes.

The results can help telecommunications companies understand customer behavior and develop effective customer retention strategies.

## Conclusion

This project demonstrates the application of supervised machine learning techniques in customer behavior analysis. By implementing Logistic Regression, it explores how historical customer data can be used to predict churn and support data-driven business decisions.

---

**Project Category:** Machine Learning | Customer Analytics | Classification
