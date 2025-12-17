# Fake News Detection Project

## Overview
Fake news has become a significant issue in today’s digital landscape, particularly during major political events such as presidential elections. This project uses machine learning techniques to detect potentially misleading or false news articles.

The approach focuses on identifying linguistic and sentiment-based patterns that commonly appear in unreliable content. The project includes data cleaning, feature engineering, sentiment analysis, and model evaluation.

A logistic regression model was implemented and evaluated using a balanced train-test split to ensure reliable performance metrics.

## Usage Instructions
1. Load the dataset containing news articles.
2. Run the preprocessing scripts to clean and tokenize text data.
3. Generate sentiment scores using VADER.
4. Train the logistic regression model.
5. Evaluate model performance using accuracy and classification metrics.

## Installation Instructions
1. Ensure Python 3 is installed.
2. Install required dependencies:
   ```bash
   pip install pandas scikit-learn nltk vaderSentiment
