# Chicago Real Estate Price Prediction 🏡

## Overview
This project builds an end-to-end machine learning pipeline to predict housing prices in Chicago using property features such as square footage, number of bedrooms, bathrooms, and property type.

The focus is on creating a **clean, practical, and interpretable workflow** without unnecessary complexity.

---

## Problem Statement
The objective is to predict **listing prices (`listPrice`)** of properties based on available structured data.

This is a **supervised regression problem**, where the goal is to minimize prediction error using metrics such as:
- Root Mean Squared Error (RMSE)
- Mean Absolute Error (MAE)

---

## Dataset
The dataset contains ~2000 real estate listings with features including:
- Property details: beds, baths, sqft, lot size
- Property type: single family, condo, etc.
- Historical information: year built
- Listing price (target variable)

---

## Project Workflow

### 1. Data Understanding
- Explored dataset structure, data types, and missing values
- Identified numerical and categorical features

### 2. Data Cleaning & Preprocessing
- Handled missing values using median/mode imputation
- Removed irrelevant features (e.g., text descriptions)
- Encoded categorical variables using one-hot encoding
- Removed outliers in target variable

### 3. Exploratory Data Analysis (EDA)
- Analyzed correlations between features and price
- Key insights:
  - `sqft` is the strongest predictor
  - Bathrooms are more predictive than bedrooms
  - Some features contribute little to prediction

### 4. Feature Engineering
- Created `property_age` from `year_built`
- Removed `lastSoldPrice` to prevent data leakage
- Dropped weak or redundant features

### 5. Model Building
Two models were trained:
- Linear Regression (baseline)
- Random Forest Regressor (non-linear model)

### 6. Model Evaluation

| Model              | MAE        | RMSE        |
|-------------------|------------|-------------|
| Linear Regression | 239,016    | 396,760     |
| Random Forest     | 203,499    | 358,123     |
| Final Pipeline    | 203,676    | 359,168     |

➡️ Random Forest outperformed Linear Regression, capturing non-linear relationships in the data.

---

## Final Pipeline
A complete pipeline was built using:
- `StandardScaler` (for structure)
- `RandomForestRegressor`

This ensures:
- Reproducibility
- Clean deployment workflow
- Consistent preprocessing

---

## Key Insights
- Property size (`sqft`) is the most important feature
- Bathrooms have strong influence on price
- Tree-based models perform better on real estate data
- Avoiding data leakage is critical for realistic performance

---

## Limitations
- Limited dataset size (~2000 rows)
- No location-based features (e.g., neighborhood, ZIP code)
- Text data was not used

---

## Future Improvements
- Add geographic features for better accuracy
- Perform hyperparameter tuning
- Try advanced models (e.g., Gradient Boosting)
- Incorporate listing descriptions using NLP

---

## Tech Stack
- Python
- Pandas, NumPy
- Scikit-learn
- Matplotlib, Seaborn

---

## Conclusion
This project demonstrates a complete machine learning workflow from raw data to a deployable pipeline, focusing on clarity, simplicity, and real-world best practices.