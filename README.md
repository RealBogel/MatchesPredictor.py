# Matches Predictor #

This project builds a sports match outcome prediction model using machine learning. It leverages historical match data, applies feature engineering (like rolling averages), and trains a classifier to forecast future results.

## Features ##

Data Handling: Uses pandas for data processing and cleaning.

Feature Engineering: Implements rolling averages and other predictors to capture form and performance trends.

Machine Learning Model: Trains a RandomForestClassifier from scikit-learn to predict match outcomes.

Evaluation Metrics: Computes accuracy and precision to assess model performance.

## Custom Utilities: ##

rolling_averages() for creating rolling statistics per team.

make_predictions() to train and test the model.

MissingDict class to handle missing values gracefully.

## Tech Stack ##

Python

pandas

scikit-learn

## Next Steps ##

Experiment with additional ML models (e.g., XGBoost, Logistic Regression).

Incorporate external data sources (e.g., player stats, weather, injuries).

Deploy as an interactive web app (Streamlit or Flask).
