# Shopify Demand Forecasting with Ridge Regression

Shopify sellers lose sales when bestsellers go out of stock, and lose money when slow products pile up.

This project predicts next week's product demand so a seller knows how much stock to reorder before it runs out.

## Problem
- Best-selling products go out of stock
- Slow products block money in inventory
- Sellers reorder by guesswork

## Approach
- Simulated Shopify-style sales data (2000 rows)
- Categorical features: product, category, city, ad channel
- Numeric features: discount, price, ad spend, rating, stock left
- One-Hot Encoding with ColumnTransformer
- Ridge Regression, with RidgeCV to select the best alpha
- Full Pipeline to prevent data leakage

## Why Ridge?
One-Hot Encoding creates many correlated columns, and some products and channels are rare. Ordinary Linear Regression becomes unstable on rare categories. Ridge adds an L2 penalty that shrinks coefficients and keeps predictions stable.

## Output
The model predicts units sold next week and calculates how many extra units to reorder.

## Tools
Python, Pandas, NumPy, Scikit-learn, Matplotlib, Google Colab

## Note
Personal learning project built on simulated data. Not affiliated with Shopify.
