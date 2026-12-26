# House Price Prediction Using Linear Regression

## 1. Project Overview

This project focuses on predicting residential house prices using Machine Learning. A Linear Regression model is trained using housing features such as living area, overall quality, year built, location-related attributes, and other property characteristics.

The project demonstrates the complete Machine Learning workflow, from data exploration and preprocessing to model training, evaluation, and prediction.

## 2. Problem Statement

House prices depend on multiple factors, including property size, quality, age, and available facilities. The objective is to develop a regression model that learns relationships between these features and predicts the sale price of a house.

## 3. Dataset

- **Dataset:** House Prices - Advanced Regression Techniques
- **Source:** Kaggle
- **Training records:** 1,460
- **Target variable:** `SalePrice`
- **Input features:** 79 explanatory features, excluding the identifier column.

[Kaggle Dataset](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques)

## 4. Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## 5. Data Preprocessing

The following preprocessing operations were performed:

- Inspected dataset structure and data types.
- Identified missing values.
- Applied median imputation to numerical features.
- Applied most-frequent imputation to categorical features.
- Encoded categorical variables using One-Hot Encoding.
- Scaled numerical features using StandardScaler.
- Separated input features (`X`) and target variable (`y`).
- Split the data into training and testing sets (80:20).

## 6. Exploratory Data Analysis

Exploratory Data Analysis was performed to understand:

- Distribution of house sale prices.
- Relationships between numerical features and sale prices.
- Differences in prices across categorical features.
- Potential outliers and unusual observations.

Visualizations were created using Matplotlib and Seaborn.

## 7. Model Development

**Algorithm:** Linear Regression

A Scikit-learn Pipeline was implemented to combine preprocessing and model training.

The dataset was divided into:
- Training data: 80%
- Testing data: 20%

The model was trained using the training dataset and evaluated using the testing dataset.

## 8. Model Evaluation

The model was evaluated using Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), and R² score.

| Metric | Result |
|---|---:|
| MAE | 20,225.32 |
| RMSE | 32,021.83 |
| R² Score | 0.8663 |

**Interpretation:** The model explains approximately 86.63% of the variation in house prices on the selected test set.

A Dummy Regressor was also used as a baseline for comparison.

| Model | MAE | R² Score |
|---|---:|---:|
| Baseline | 59,568.25 | -0.0250 |
| Linear Regression | 20,225.32 | 0.8663 |

## 9. Cross-Validation

Five-fold cross-validation was performed to evaluate model consistency.

- Average R² Score: 0.7847
- Standard Deviation: 0.0377

The results indicate that the model performs reasonably consistently across the five validation folds.

## 10. Conclusion

The project successfully demonstrates how Linear Regression can be used to predict house prices based on property characteristics.

The model performed substantially better than the baseline model. Cross-validation also provided a more reliable assessment of its performance.

## 11. Future Improvements

- Experiment with Random Forest Regression.
- Explore Gradient Boosting algorithms.
- Improve feature engineering.
- Investigate outliers and prediction errors.
- Compare models using cross-validation.
