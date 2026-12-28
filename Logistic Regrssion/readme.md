# Customer Classification Using Machine Learning

## Project Overview
This project uses Machine Learning to classify customers based on their details and predict whether they are likely to leave a service (Customer Churn) or continue using it.

The project uses Logistic Regression to predict customer churn based on customer information such as tenure, monthly charges, total charges, and service details.

## Dataset
- **Dataset:** Telco Customer Churn Dataset
- **Source:** Kaggle
- **Target Column:** Churn
- **Classes:**
  - 0 – No Churn
  - 1 – Churn

## Technologies Used
- Python
- Pandas
- Scikit-learn
- Jupyter Notebook

## Machine Learning Algorithm
**Logistic Regression**

Logistic Regression is a supervised machine learning algorithm used for classification problems. It predicts whether a customer belongs to the Churn or No Churn category.

## Project Workflow
1. Import the required libraries.
2. Load the customer churn dataset.
3. Explore and understand the dataset.
4. Handle missing values.
5. Select numerical and categorical features.
6. Apply StandardScaler for numerical data.
7. Apply OneHotEncoder for categorical data.
8. Split the dataset into training and testing sets.
9. Train the Logistic Regression model.
10. Evaluate the model using classification metrics.

## Model Evaluation
The model is evaluated using:

- Accuracy Score
- Confusion Matrix
- Classification Report
- Precision
- Recall
- F1-Score

## Output
The model predicts whether a customer is likely to leave the service or continue using it.

It also displays sample actual and predicted customer churn results.

## Conclusion
This project demonstrates how Machine Learning can be used for customer classification. It helps identify customers who are likely to leave a service and supports businesses in improving customer retention.

## Author
Madhumitha

