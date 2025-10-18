# Spam Detector Project

A machine learning project to classify SMS messages as spam or ham (non-spam) using logistic regression.

## Project Overview

This project implements a spam detection system that can classify text messages as either spam or legitimate (ham). The model is trained on a dataset of 5,572 SMS messages and uses natural language processing techniques to extract features from the text.

## Dataset

- **Source**: `spam.csv`
- **Size**: 5,572 messages
- **Columns**:
  - `Category`: Message classification (spam/ham)
  - `Message`: The actual text content
  - `Spam`: Binary encoding (1 for spam, 0 for ham)

## Methodology

### 1. Data Preprocessing
- Loaded and explored the dataset
- Converted categorical labels to binary (0 for ham, 1 for spam)
- Analyzed class distribution

### 2. Feature Engineering
- Used CountVectorizer to convert text messages into numerical features
- Created a frequency matrix of words
- Split data into training (70%) and testing (30%) sets

### 3. Model Training
- Implemented Logistic Regression classifier
- Trained on the vectorized text features

### 4. Model Evaluation
- Made predictions on the test set
- Calculated multiple performance metrics

## Results

The model achieved excellent performance:

- **Accuracy**: 98.15%
- **Precision**: 98.54%
- **Recall**: 87.83%
- **F1-Score**: 92.87%

### Confusion Matrix:
[[1439 3]
[ 28 202]]

- **True Negatives**: 1439 (correctly identified ham)
- **False Positives**: 3 (ham incorrectly classified as spam)
- **False Negatives**: 28 (spam incorrectly classified as ham)
- **True Positives**: 202 (correctly identified spam)

## Technologies Used

- Python
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn

## Key Libraries

- `CountVectorizer` for text feature extraction
- `LogisticRegression` for classification
- Various metrics from `sklearn.metrics`

## Files

- `spam_detector.ipynb`: Main Jupyter notebook with complete implementation
- `spam.csv`: Dataset file
- `README.md`: Project documentation

This project demonstrates effective text classification using machine learning and provides a solid foundation for building more sophisticated spam detection systems.