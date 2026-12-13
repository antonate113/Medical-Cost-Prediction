# Medical Cost Prediction - Final Report

## 1. Project Overview

This project aims to predict individual medical insurance costs using Machine Learning regression models.

The dataset contains demographic and lifestyle information, including age, BMI, smoking status, number of children, sex, and region.

The target variable is `charges`, which represents individual medical insurance costs.

## 2. Project Objectives

- Analyze medical insurance data.
- Identify important factors affecting insurance charges.
- Perform data cleaning and feature engineering.
- Apply preprocessing techniques.
- Train and compare multiple regression models.
- Select the best-performing model.
- Evaluate model performance using appropriate metrics.
## 3. Dataset Description

The dataset contains 1,338 original records and 7 columns.

### Features
- `age`: Individual's age.
- `sex`: Individual's sex.
- `bmi`: Body Mass Index.
- `children`: Number of children.
- `smoker`: Smoking status.
- `region`: Residential region.
- `charges`: Individual medical insurance cost (Target).

### Data Cleaning
- Checked for missing values.
- Identified and removed one duplicate record.
- The cleaned dataset contains 1,337 records.
- Outliers in medical charges were identified using the IQR method but were retained because they may represent genuine high medical costs.

## 4. Feature Engineering

Two additional features were created:

- `age_group`: Categorizes individuals into five age groups.
- `bmi_category`: Categorizes BMI into four groups (Underweight, Normal, Overweight, and Obese).

These features were created to explore the relationship between age groups, BMI categories, and medical insurance charges.

## 5. Data Preprocessing

The following preprocessing techniques were applied:

- Split the dataset into training (80%) and testing (20%) sets.
- Converted smoking status into binary values (0 and 1).
- Applied One-Hot Encoding to categorical variables such as sex and region.
- Applied Ordinal Encoding to age groups and BMI categories.
- Used StandardScaler to standardize numerical features.
- Fitted preprocessing transformations on training data and applied them to testing data to avoid data leakage.

### Final Dataset Shapes
- Training features: 1,069 records × 11 features.
- Testing features: 268 records × 11 features.
## 6. Model Training

Five regression models were trained and evaluated:

1. Linear Regression
2. Ridge Regression
3. Lasso Regression
4. Decision Tree Regressor
5. Random Forest Regressor

### Hyperparameter Tuning

GridSearchCV with 5-fold cross-validation was used to tune the following models:

- Ridge Regression
- Lasso Regression
- Decision Tree Regressor
- Random Forest Regressor

### Best Hyperparameters

**Ridge Regression**
- Best alpha: 1

**Lasso Regression**
- Best alpha: 10

**Decision Tree**
- max_depth: 5
- min_samples_leaf: 4
- min_samples_split: 2

**Random Forest**
- n_estimators: 200
- max_depth: 5
- min_samples_split: 5
- min_samples_leaf: 4

## 7. Model Evaluation

The models were evaluated using:

- MAE (Mean Absolute Error)
- RMSE (Root Mean Squared Error)
- R² Score (Coefficient of Determination)

### Test Set Results

| Model | MAE | RMSE | R² Score |
|---|---:|---:|---:|
| Random Forest | 2365.40 | 4202.35 | 0.9039 |
| Decision Tree | 2586.41 | 4381.62 | 0.8955 |
| Linear Regression | 4395.47 | 6016.83 | 0.8030 |
| Lasso | 4401.24 | 6029.80 | 0.8021 |
| Ridge | 4411.53 | 6031.97 | 0.8020 |

### Cross-Validation Results

Random Forest achieved the lowest mean cross-validation RMSE:

- Random Forest: 4601.25
- Decision Tree: 4807.35
- Lasso: 6086.52
- Ridge: 6086.64
- Linear Regression: 6088.28

## 8. Best Model Selection

The tuned Random Forest Regressor was selected as the best-performing model.

It achieved:

- MAE: 2365.40
- RMSE: 4202.35
- R² Score: 0.9039

The model explained approximately 90.39% of the variance in medical insurance charges on the test set.
## 9. Feature Importance

Feature importance analysis was performed using the tuned Random Forest model.

The most important features were:

| Feature | Importance |
|---|---:|
| Smoker | 0.6818 |
| Age | 0.1176 |
| BMI | 0.1070 |
| BMI Category | 0.0712 |
| Children | 0.0120 |

Smoking status was the most influential feature according to the Random Forest model, followed by age and BMI.

These importance scores describe the model's reliance on each feature and do not establish causal relationships.

## 10. Residual Analysis

Residual analysis was conducted to investigate the prediction errors of the selected Random Forest model.

Key observations:

- The mean residual was approximately -76.41.
- Most residuals were distributed around the zero-error line.
- Some large positive residuals indicated significant underprediction.
- Prediction errors were relatively similar between smokers and non-smokers.
- The model struggled with some unusually high medical charges.

Overall, the model performed well, but individual predictions may still contain substantial errors.

## 11. Project Conclusion

This project demonstrated the application of a complete Machine Learning regression workflow for predicting medical insurance costs.

The tuned Random Forest Regressor achieved the best overall performance among the five evaluated models, with an R² score of 0.9039.

The analysis also highlighted the importance of smoking status, age, and BMI in the model's predictions.

### Future Improvements

- Experiment with additional regression algorithms.
- Apply more advanced feature engineering techniques.
- Investigate alternative preprocessing strategies.
- Evaluate the model on additional datasets.
- Develop a user interface for making individual predictions.