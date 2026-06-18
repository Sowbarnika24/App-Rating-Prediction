# App Rating Prediction - Google Play Store

## Overview
Analyzed 7,418 apps from the Google Play Store to understand what factors influence app ratings, and built a Random Forest model to predict ratings.

## Key Findings
- Total apps analyzed: 7,418
- Average app rating: 4.17 / 5
- 92.7% of apps are Free — only 7.3% are Paid
- Most common category: Family
- Top predictor of rating: Number of Reviews (42% importance)
- App Size is the 2nd most important factor (38% importance)
- App ratings are largely subjective — hard to predict from numbers alone

## Machine Learning Model
- Algorithm: Random Forest Regressor
- Features used: Reviews, Size, Installs, Price, Content Rating, Type
- RMSE: 0.5637 (average prediction error of 0.56 stars)

## Tools & Technologies
- Python: Pandas, NumPy, Matplotlib, Seaborn
- Machine Learning: Scikit-learn (Random Forest)
- Jupyter Notebook

## Visualizations
![App Analysis](app_analysis.png)
![Feature Importance](feature_importance.png)

## Dataset
Google Play Store Apps dataset — available on Kaggle

---
Part of my Data Analytics Portfolio | github.com/Sowbarnika24