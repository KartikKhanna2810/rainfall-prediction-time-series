# Rainfall Prediction using Time Series Analysis

# Overview

This project analyzes and predicts rainfall patterns in India using historical climate data from 1901 to 2015. It applies multiple time series forecasting techniques to capture seasonal trends and generate accurate predictions.

# Features

* Analysis of 100+ years of rainfall data
* Time series preprocessing and transformation
* Stationarity testing using ADF test
* Multiple forecasting models implemented and compared
* Performance evaluation using standard metrics

# Tech Stack

* Python
* Pandas, NumPy
* Matplotlib
* Statsmodels
* TensorFlow

# Models Used

* ARIMA
* SARIMA
* Holt-Winters Exponential Smoothing (Best Performing)
* LSTM (Deep Learning)

# Dataset

This project uses the "Rainfall in India" dataset available on Kaggle:

 https://www.kaggle.com/datasets/rajanand/rainfall-in-india?select=rainfall+in+india+1901-2015.csv

The dataset contains monthly rainfall data for Indian meteorological subdivisions from 1901 to 2015, making it suitable for time series forecasting.

Note:
The dataset repository also includes a district-wise rainfall dataset. However, this project uses only the **state/subdivision-level dataset**, as it provides long-term time-series data required for forecasting models.

Due to size limitations, the dataset is not included in this repository. Please download it from the above link before running the notebook.


# Evaluation Metrics

* RMSE
* MAE
* MAPE

# Results

* Holt-Winters model performed best due to strong seasonality
* Classical models outperformed LSTM for this dataset size

# How to Run

1. Open the notebook in Google Colab / Jupyter Notebook
2. Download dataset from the link above
3. Upload the dataset file
4. Run all cells sequentially

# Project Structure

* `TSA_Project_SourceCode.ipynb` → Main notebook
* Dataset (external link provided)
* Supporting report and presentation files

# Conclusion

This project demonstrates that classical statistical models can outperform deep learning models in time series forecasting when dealing with limited and highly seasonal datasets.
Developed for academic learning and practical understanding of time series forecasting

