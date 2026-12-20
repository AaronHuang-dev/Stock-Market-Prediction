# Stock Market Prediction – Deep Learning Analysis

## Overview

This project investigates whether deep learning models can predict next-day stock price movements using historical S&P 500 market data, technical indicators, and financial time-series analysis.

## Skills Demonstrated

- Python
- PyTorch
- NumPy and Pandas
- Machine Learning
- Deep Learning
- LSTM
- CNN
- Financial Time-Series Analysis
- Feature Engineering
- Hyperparameter Optimization
- Data Visualization
- Model Evaluation

## Project Highlights

- Analyzed 619,040 historical stock records across 505 stocks
- Generated 592,578 valid time-series sequences
- Engineered 12 input features, including 7 technical indicators
- Compared LSTM, CNN, and CNN-LSTM architectures
- Evaluated 28 model candidates through systematic experiments
- Investigated overfitting, regularization, and model generalization
- Reduced model parameter count by approximately 73.75%
- Reduced training time by approximately 60% in early-stopping experiments

## Model Performance

| Metric | Result |
|---|---:|
| Validation Accuracy | 51.72% |
| Test Accuracy | 51.22% |
| Majority-Class Test Baseline | 53.49% |

The final model did not outperform the majority-class test baseline, highlighting the challenges of financial time-series prediction and model generalization.

## Dataset

- [S&P 500 Stock Data – Kaggle](https://www.kaggle.com/datasets/camnugent/sandp500)
- Data period: 2013–2018

## Project Notebook

See the full implementation, experiments, visualizations, and research findings:

[View Jupyter Notebook](./Stock_Market_Prediction.ipynb)

## How to Run

1. Download the dataset from Kaggle.
2. Open the notebook in Google Colab.
3. Upload `all_stocks_5yr.csv` to `/content/`.
4. Enable GPU acceleration.
5. Run all notebook cells in order.
