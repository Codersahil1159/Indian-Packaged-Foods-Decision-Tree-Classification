# Indian Packaged Foods Classification Using Decision Tree

## Project Overview

This project focuses on classifying Indian packaged food products into different categories using Machine Learning.

A Decision Tree Classifier is implemented to predict the category of packaged food products based on their nutritional information and product characteristics.

The model uses features such as calories, carbohydrates, proteins, fats, sugar, sodium, dietary fiber, cholesterol, serving size, and price to classify food products.

## Objectives

- Explore and understand the Indian packaged food dataset.
- Perform Exploratory Data Analysis (EDA).
- Handle missing values and clean the dataset.
- Analyze nutritional information of packaged food products.
- Identify patterns and relationships between nutritional features.
- Apply data preprocessing and encoding techniques.
- Build a Decision Tree Classification model.
- Evaluate model performance using classification metrics.
- Predict the category of a new packaged food product.

## Dataset Information

- **Initial Records:** 852
- **Final Records:** 791
- **Initial Features:** 25 columns
- **Features Used for Modeling:** 14
- **Target Variable:** Category
- **Problem Type:** Multi-class Classification

### Food Categories

The dataset contains the following 13 categories:

1. BISCUIT
2. JUICE
3. CAKE
4. WAFFLE
5. WAFER
6. SNACKS
7. CHOCOLATE
8. SWEETS
9. INSTANT FOOD
10. SAUCE
11. SPREAD
12. DAIRY
13. ICEREAMES

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow

1. Import Required Libraries
2. Load Dataset
3. Understand Dataset Structure
4. Data Cleaning and Preprocessing
5. Missing Value Analysis
6. Remove Unnecessary Columns
7. Duplicate Record Checking
8. Exploratory Data Analysis (EDA)
9. Univariate Analysis
10. Outlier Detection Using Box Plots
11. Correlation Analysis
12. Bivariate Analysis
13. Feature Selection
14. Label Encoding
15. Train-Test Split
16. Decision Tree Model Building
17. Model Prediction
18. Model Evaluation
19. Decision Tree Visualization
20. New Product Category Prediction

## Exploratory Data Analysis

The following analyses were performed:

- Calories distribution
- Carbohydrates distribution
- Protein distribution
- Total fat distribution
- Saturated fat distribution
- Sugar distribution
- Outlier detection using box plots
- Correlation analysis using a heatmap
- Nutritional feature comparison across food categories

## Machine Learning Model

### Decision Tree Classifier

A Decision Tree Classifier is a supervised Machine Learning algorithm used for classification tasks.

The model splits the dataset into different branches based on feature values to predict the target category.

**Model Parameters:**

- Criterion: Gini
- Splitter: Best
- Max Depth: 5
- Min Samples Split: 2
- Min Samples Leaf: 1
- Random State: Not specified

### Train-Test Split

- Training Data: 80%
- Testing Data: 20%
- Random State: 42
- Stratification: Applied

## Model Evaluation

The model was evaluated using the following classification metrics:

- Accuracy Score
- Precision Score
- Recall Score
- F1 Score
- Confusion Matrix
- Classification Report

### Model Performance

| Evaluation Metric | Score |
|---|---:|
| Accuracy | 62.89% |
| Weighted Precision | 71.53% |
| Weighted Recall | 62.89% |
| Weighted F1 Score | 64.83% |

## New Product Prediction

The trained model was also tested with a new packaged food product using nutritional information such as:

- Serving Size: 50 g
- Calories: 220 kcal
- Carbohydrates: 25 g
- Proteins: 12 g
- Total Fat: 10 g
- Sugar: 5 g
- Sodium: 150 mg
- Price: ₹30

**Predicted Category:** ICEREAMES

## Conclusion

This project demonstrates how Machine Learning can be used to classify Indian packaged food products based on their nutritional values and characteristics.

The Decision Tree Classifier achieved an accuracy of approximately 62.89% on the test dataset.

The project provided practical experience in data cleaning, exploratory data analysis, feature selection, label encoding, classification model development, and model evaluation.

## Author

Data Science & Machine Learning Project
