# Multiple Linear Regression – Sales Prediction

## Project Description
This project uses Multiple Linear Regression, a supervised machine learning algorithm, to predict product sales based on Quantity and Discount.

The project uses the Sample Superstore dataset and Python libraries to train a regression model and make sales predictions.

## Objective
- Understand Multiple Linear Regression.
- Predict sales using multiple independent variables.
- Compare actual sales with predicted sales.
- Evaluate the performance of the regression model.

## Dataset
**Dataset:** Sample Superstore Dataset

- Total Records: 9,994
- Total Columns: 21

### Selected Features

| Variable | Description |
|---|---|
| Quantity | Number of products ordered |
| Discount | Discount given on products |
| Sales | Target variable to be predicted |

- Independent Variables (X): Quantity, Discount
- Dependent Variable (Y): Sales

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Project Workflow

1. Import required Python libraries.
2. Load the Sample Superstore dataset.
3. Explore the dataset using head(), info(), describe().
4. Check for missing values.
5. Select Quantity and Discount as independent variables.
6. Select Sales as the dependent variable.
7. Split the dataset into training and testing data (80:20).
8. Train the Multiple Linear Regression model.
9. Predict sales values.
10. Compare actual and predicted sales.
11. Evaluate the model using MAE and R² Score.
12. Visualize the results using Matplotlib.

## Model Evaluation

The model is evaluated using:

- Mean Absolute Error (MAE)
- R² Score

### Results

| Evaluation Metric | Result |
|---|---:|
| Mean Absolute Error | 274.98 |
| R² Score | 0.0363 |

## Visualization
The project includes a graph showing:
- Blue points – Actual Sales
- Red line – Predicted Sales

##  Project Structure

```text
Multiple-Linear-Regression/
│
├── MLR.ipynb
├── Sample - Superstore.csv
└── README.md
```

## Conclusion
This project demonstrates how Multiple Linear Regression can be used for sales prediction using Quantity and Discount.

It helped me understand data preprocessing, model training, prediction, model evaluation, and data visualization using Python.

## Author
Madhumitha

