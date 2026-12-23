# Multivariate Regression: Sunspot Prediction

This project demonstrates multivariate regression using TensorFlow to predict sunspot activity one year ahead. It's designed as a self-contained uv project for reproducible analysis.

## Features

- **Time Series Analysis**: Comprehensive exploration of sunspot data with ACF/PACF plots
- **Feature Engineering**: Moving averages and seasonal features
- **Deep Learning**: LSTM model for time series prediction
- **Uncertainty Quantification**: Confidence intervals for predictions
- **Reproducible Environment**: All dependencies managed with uv

## Quick Start

From the quarto_blog root directory:

```bash
# Test the environment
uv run --project blog/posts/tutorials/deep_learning/multivariate_regression python -c "import tensorflow as tf; print('Environment ready!')"

# Run the analysis
uv run --project blog/posts/tutorials/deep_learning/multivariate_regression jupyter notebook multivariate_regression_tf.qmd
```

## Dependencies

All dependencies are defined in `pyproject.toml`:
- Python 3.13 and TensorFlow 2.22+ (CPU on macOS, NVIDIA GPU on Linux and Colab)
- Kagglehub for dataset download
- Pandas, NumPy for data manipulation
- Matplotlib for visualization
- Scikit-learn for the linear model
- Statsmodels for time series analysis

## Project Structure

```
multivariate_regression/
├── multivariate_regression_tf.qmd  # Main analysis notebook
├── pyproject.toml                  # Project dependencies
├── README.md                       # This file
└── data/                          # Data directory (created by kagglehub)
    └── robervalt/
        └── sunspots/
            └── Sunspots.csv       # Downloaded dataset
```

## Results

Predicting each of the next 12 months, on the test years 1999-2021 (average error in sunspots):

| Method | Error |
|---|---|
| Repeating the last month | 22.0 |
| Linear model | 17.0 |
| CNN + LSTM network | 16.8 |

The linear model does about as well as the network. The post explains why.
