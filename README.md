# 📈 Stock Price Prediction using GRU (Gated Recurrent Unit)

A Deep Learning-based stock price prediction project that fetches historical stock data using `yfinance` and utilizes a Recurrent Neural Network (RNN) architecture with **GRU layers** to forecast future stock prices. 

This repository specifically demonstrates fetching and predicting the stock trends of **Reliance Industries Limited (RELIANCE.NS)**.

---

## 🚀 Features

* **Real-time Data Fetching:** Automatically downloads historical stock data using the Yahoo Finance API (`yfinance`).
* **Data Preprocessing:** Handles missing values and normalizes sequential data using `MinMaxScaler` for optimal neural network performance.
* **Deep Learning Architecture:** Implements a multi-layer **Gated Recurrent Unit (GRU)** network built with TensorFlow/Keras.
* **Custom Date Forecasting:** Predicts the price for any specific target date based on a lookback window of the previous 24 days.
* **Multi-step Future Forecasting:** Capable of rolling predictions to forecast stock prices for the upcoming days recursively.

---

## 🛠️ Tech Stack & Dependencies

* **Language:** Python
* **Data Source:** `yfinance`
* **Data Manipulation:** `pandas`, `numpy`
* **Machine Learning:** `scikit-learn` (MinMaxScaler)
* **Deep Learning Framework:** `TensorFlow` / `Keras`

---

## 📦 Installation & Setup

1. **Clone the repository:**
```bash
   git clone [https://github.com/YOUR_USERNAME/YOUR_REPOSITORY_NAME.git](https://github.com/YOUR_USERNAME/YOUR_REPOSITORY_NAME.git)
   cd YOUR_REPOSITORY_NAME
