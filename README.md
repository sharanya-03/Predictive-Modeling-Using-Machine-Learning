# Predictive Modeling Using Machine Learning

## Project Overview

This project demonstrates the complete machine learning workflow for predictive modeling using the Titanic dataset. The objective is to predict passenger survival based on demographic and travel-related features. Multiple supervised learning algorithms were implemented and compared to identify the best-performing model.

## Objectives

- Perform Exploratory Data Analysis (EDA)
- Clean and preprocess the dataset
- Train multiple machine learning models
- Evaluate model performance using standard metrics
- Visualize results using Confusion Matrix and ROC Curve
- Compare model accuracy and performance

## Dataset

Dataset Used: Titanic Dataset

Source:
https://www.kaggle.com/competitions/titanic/data

The dataset contains information about Titanic passengers, including age, gender, passenger class, fare, and survival status.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
- Jupyter Notebook
- VS Code
- Git & GitHub

## Machine Learning Algorithms

### Logistic Regression
A statistical classification algorithm used as a baseline model.

### Decision Tree Classifier
A tree-based model that makes predictions using a series of decision rules.

### Random Forest Classifier
An ensemble learning method that combines multiple decision trees to improve prediction accuracy and reduce overfitting.

## Data Preprocessing

- Handled missing values
- Removed unnecessary columns
- Converted categorical variables into numerical format
- Split data into training and testing sets

## Model Evaluation

The models were evaluated using:

- Accuracy Score
- Confusion Matrix
- ROC Curve
- AUC Score

## Results

The Random Forest Classifier achieved the best performance among the tested models and provided the highest prediction accuracy on the test dataset.

## Visualizations

### Confusion Matrix
Displays correct and incorrect classifications made by the model.

### ROC Curve
Shows the trade-off between True Positive Rate and False Positive Rate and measures classification performance using AUC.

## Project Structure

```text
Predictive-Modeling-ML/
│
├── data/
│   └── train.csv
│
├── outputs/
│   ├── confusion_matrix.png
│   └── roc_curve.png
│
├── notebooks/
│   └── analysis.ipynb
│
├── requirements.txt
├── README.md
└── .gitignore
```

## Key Learnings

- Data preprocessing and cleaning
- Exploratory Data Analysis (EDA)
- Supervised machine learning techniques
- Model evaluation and comparison
- Data visualization
- GitHub project management

## Future Improvements

- Hyperparameter tuning
- Cross-validation
- Feature engineering
- Deployment using Flask or Streamlit
- Testing additional machine learning algorithms

## Author

Developed as a machine learning predictive modeling project to gain practical experience in supervised learning and model evaluation.
