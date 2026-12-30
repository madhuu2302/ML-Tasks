# Email Spam Detection Using Machine Learning

## About the Project

Email Spam Detection is a Machine Learning project that identifies whether a message is **Spam** or **Not Spam (Ham)** using Natural Language Processing (NLP) and text classification techniques.

This project uses TF-IDF for text feature extraction and the Multinomial Naive Bayes algorithm to classify messages based on their textual patterns.

## Project Objective

The main objective of this project is to develop a Machine Learning model that can distinguish unwanted or fraudulent messages from legitimate messages, helping improve message security and reduce spam.

## Dataset

- **Dataset Name:** SMS Spam Collection Dataset
- **Total Messages (Original):** 5,572
- **Ham Messages (Original):** 4,825
- **Spam Messages (Original):** 747
- **Duplicate Records Removed:** 403
- **Final Dataset Size:** 5,169 messages
- **Dataset Source:** Kaggle

## Technologies Used

| **Technology**   | **Purpose**             |
| ---------------- | ----------------------- |
| Python           | Programming Language    |
| Pandas           | Data Manipulation       |
| NumPy            | Numerical Operations    |
| Scikit-learn     | Machine Learning        |
| Matplotlib       | Data Visualization      |
| TF-IDF           | Text Feature Extraction |
| Jupyter Notebook | Development Environment |

## Project Workflow

1. Dataset Collection
2. Data Loading and Exploration
3. Data Cleaning and Preprocessing
4. Duplicate Record Removal
5. Text Feature Extraction using TF-IDF
6. Training and Testing Data Split
7. Model Training using Multinomial Naive Bayes
8. Spam and Ham Prediction
9. Model Evaluation

## Key Features

- Automatic spam and ham message classification.
- Text preprocessing and feature extraction.
- TF-IDF-based text representation.
- Machine Learning-based prediction.
- Identification of unwanted messages.
- Model performance evaluation using classification metrics.

## Machine Learning Algorithm

**Multinomial Naive Bayes**

Multinomial Naive Bayes is a supervised Machine Learning algorithm commonly used for text classification tasks. It is used in this project to classify messages into Spam and Ham categories.

## Model Performance

The model was evaluated using test data.

| **Evaluation Metric** | **Score** |
| --------------------- | --------- |
| Accuracy              | 96.62%    |
| Precision             | 98.98%    |
| Recall                | 74.05%    |

### Confusion Matrix

|             | **Predicted Ham** | **Predicted Spam** |
| ----------- | ----------------- | ------------------ |
| Actual Ham  | 902               | 1                  |
| Actual Spam | 34                | 97                 |

The model achieved 96.62% accuracy on the test dataset.

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/your-repository.git
```

### 2. Navigate to the Project Folder

```bash
cd your-repository
```

### 3. Install Required Libraries

```bash
pip install pandas numpy scikit-learn matplotlib
```

### 4. Run the Project

Open the Jupyter Notebook in VS Code or Jupyter Notebook and execute the cells to perform spam detection.

## Learning Outcomes

Through this project, I gained practical knowledge of:

- Natural Language Processing (NLP).
- Text preprocessing and feature extraction.
- TF-IDF vectorization.
- Supervised Machine Learning.
- Naive Bayes classification.
- Model training and testing.
- Model evaluation techniques.

## Conclusion

This project demonstrates how Machine Learning and Natural Language Processing can be used to identify spam messages automatically. Using TF-IDF and the Multinomial Naive Bayes algorithm, the model achieved 96.62% accuracy on the test dataset.

## Author

**Madhumitha**

B.Sc. Computer Science with Artificial Intelligence
