# Used Car Price Prediction System

An end-to-end Machine Learning project that predicts used car listing prices using real-world Craigslist vehicle listings.

## Project Overview

This project aims to estimate the advertised listing price of a used vehicle based on its specifications and available information.

The project covers the complete Machine Learning workflow, from data preprocessing and feature engineering to model development, evaluation, and deployment.

## Dataset

- **Source:** [Craigslist Cars & Trucks Dataset](https://www.kaggle.com/datasets/austinreese/craigslist-carstrucks-data)
- **Target:** Vehicle listing price.
- **Note:** Predictions represent advertised listing prices, not actual vehicle sale prices.

## Machine Learning Models

The following models were developed and evaluated:

- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor
- CatBoost Regressor

**Final Model:** CatBoost Regressor

## Final Model Performance

| Metric | Test Result |
|---|---:|
| MAE | $4,056.88 |
| RMSE | $8,964.28 |
| R² Score | 0.8066 |

## Technologies Used

- Python
- Pandas & NumPy
- Scikit-learn
- CatBoost
- Matplotlib & Seaborn
- Gradio
- Google Colab

## Project Structure

```text
Used-Car-Price-Prediction/
├── notebooks/
├── data/
├── models/
├── results/
├── reports/
└── README.md
```

## Deployment

An interactive prediction interface was developed using Gradio, allowing users to enter vehicle specifications and receive an estimated listing price.

## Project Status

Model development, evaluation, and initial deployment completed.

---

**Author:** [Abdelrahman Korat](https://github.com/Abdelrahman-Korat)
