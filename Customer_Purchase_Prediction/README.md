# Customer Purchase Prediction Using Classification Algorithms

## Project Overview
This project builds a basic classification model to predict whether a customer will purchase a product or service based on their demographic and behavioral data.

## Dataset
The project uses a synthetic Online Customer Dataset with features including:
- Age
- Gender
- Annual Income
- Spending Score
- Previous purchase behavior
- Engagement metrics

## Project Tasks / Workflow
1. **Data Loading & Understanding**: Load the dataset using pandas, display first few rows, dataset shape, and column details. Identify the target variable (Purchase / Not Purchase).
2. **Data Preprocessing**: Handle missing values, encode categorical variables, scale numerical features, split data into training and testing sets.
3. **Exploratory Data Analysis (EDA)**: Plot distributions of key features, visualize correlations using heatmaps, identify customer behavior patterns.
4. **Model Building**: Implement classification algorithms including Logistic Regression, Decision Tree, Random Forest, and K-Nearest Neighbors (KNN).
5. **Model Evaluation**: Compare models using Accuracy, Precision, Recall, F1-Score, and Confusion Matrix. Select the best-performing model.
6. **Final Deliverables**: Clean and documented notebook, visualizations, final model comparison summary, explanation of project insights.

## Learning Outcomes
- Understand how classification models work
- Learn how to preprocess and analyze real data
- Generate and interpret evaluation metrics
- Build confidence in ML model implementation

## Setup Instructions
1. Install required packages: `pip install -r requirements.txt`
2. Open the Jupyter notebook: `Customer_Purchase_Prediction.ipynb`
3. Run the cells in order to execute the project.

## Files
- `Customer_Purchase_Prediction.ipynb`: Main notebook with code and analysis
- `requirements.txt`: Python dependencies
- `README.md`: This file