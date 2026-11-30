# Amazon Review Sentiment Analysis

## Project Overview
This project uses Machine Learning and Natural Language Processing (NLP) to analyze Amazon customer reviews and classify them as Positive or Negative.

The model learns patterns from customer review text and predicts the sentiment of new reviews.

## Objectives
- Analyze customer reviews.
- Preprocess and clean text data.
- Convert text into numerical features using TF-IDF.
- Train a Logistic Regression model.
- Evaluate model performance using Accuracy, F1-score, and Confusion Matrix.
- Predict sentiment for new customer reviews.

## Dataset
The dataset contains Amazon customer reviews and ratings.

Important columns used:
- `overall` – Customer rating.
- `review text` – Review written by the customer.

Sentiment labels:
- Rating 4 or 5 → Positive
- Rating 1 or 2 → Negative
- Rating 3 → Neutral (excluded from binary classification)

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- NLP
- TF-IDF
- Logistic Regression
- Jupyter Notebook

## Project Workflow
1. Load the dataset.
2. Explore the data.
3. Handle missing values.
4. Create sentiment labels.
5. Remove neutral reviews.
6. Clean and preprocess text.
7. Split data into training and testing sets.
8. Apply TF-IDF.
9. Train Logistic Regression.
10. Evaluate model performance.
11. Test new reviews.
12. Save the trained model.

## Model Evaluation
The model was evaluated using:
- Accuracy Score
- F1-Score
- Classification Report
- Confusion Matrix

## Key Learning Outcomes
- Data cleaning and preprocessing
- NLP text processing
- TF-IDF feature extraction
- Machine Learning model training
- Model evaluation
- Sentiment prediction

## Project Files
- `sentiment_analysis.ipynb` – Project code and analysis
- `README.md` – Project documentation
- `amazon reviews.csv` – Dataset
- `amazon_sentiment_model.pkl` – Saved trained model

## Author
 Srija Bag | BCA Student | Machine Learning Project
