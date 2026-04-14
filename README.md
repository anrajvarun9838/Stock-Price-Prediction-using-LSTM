# Stock Price Prediction using LSTM

This project demonstrates **Stock Price Prediction** using an **LSTM (Long Short-Term Memory) Neural Network** model. It fetches **Reliance Industries stock market data** from Yahoo Finance using `yfinance`, preprocesses the dataset, trains an LSTM model, and predicts the closing stock prices.  
The project also visualizes **Actual vs Predicted Closing Prices** and predicts the **next day stock price**.

---

## Project Overview

Stock price prediction is one of the most useful applications of **Deep Learning and Time Series Forecasting**.  
In this project:

✅ Reliance stock data is collected from Yahoo Finance  
✅ Data is cleaned and scaled using MinMaxScaler  
✅ Time-series sequences are created using sliding window technique  
✅ LSTM model is trained using TensorFlow/Keras  
✅ Actual vs Predicted graph is generated  
✅ Next day stock price is predicted  

---

## Features

- Automatically downloads **10 years daily stock data**
- Preprocesses and cleans dataset
- Scales data using MinMaxScaler
- Creates sequences of last **60 days**
- Trains an LSTM deep learning model
- Predicts closing prices on test data
- Plots **Actual vs Predicted Closing Price**
- Predicts **Next Day Closing Price**

---

## Technologies Used

- **Python**
- **yfinance**
- **NumPy**
- **Pandas**
- **Matplotlib**
- **Scikit-learn**
- **TensorFlow / Keras (LSTM)**

---

## Dataset Information

- Stock Symbol: **RELIANCE.NS**
- Data Source: **Yahoo Finance**
- Period: **10 Years**
- Interval: **1 Day**
- Used Feature: **Closing Price**

---

## Model Architecture

The LSTM model consists of:

- LSTM Layer (50 units, return_sequences=True)
- Dropout Layer (0.2)
- LSTM Layer (50 units, return_sequences=False)
- Dropout Layer (0.2)
- Dense Output Layer (1 unit)

Loss Function: **Mean Squared Error (MSE)**  
Optimizer: **Adam**

---