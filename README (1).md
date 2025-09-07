
# 📈 Stock Market Prediction and Forecasting using Stacked LSTM

![Project Banner](Screenshot%202025-09-07%20085934.png)

## 📌 Overview
This project demonstrates **stock price prediction** using **Stacked LSTM (Long Short-Term Memory)** networks.
We trained the model on **historical Apple (AAPL) stock price data** and predicted future closing prices.
The project visualizes stock price trends, training losses, and prediction accuracy.

---

## 🚀 Features
- Fetches stock market data using **Tiingo API** or CSV files.
- Preprocesses the dataset for **LSTM model training**.
- Implements a **Stacked LSTM** architecture for time series forecasting.
- Visualizes stock prices, model loss, and prediction results.
- Generates future forecasts for the stock price.

---

## 🗂 Dataset
- **Source:** Tiingo API / AAPL.csv
- **Ticker:** AAPL (Apple Inc.)
- **Duration:** 2010 - 2023
- **Features Used:** `date`, `close`

---

## ⚡ Tech Stack
- **Language:** Python 🐍
- **Frameworks:** TensorFlow / Keras
- **Data Processing:** Pandas, NumPy
- **Visualization:** Matplotlib
- **API:** Tiingo API

---

## 🛠 Installation & Setup

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/your-username/Stock-Market-Prediction.git
cd Stock-Market-Prediction
```

### 2️⃣ Install Required Libraries
```bash
pip install -r requirements.txt
```

**requirements.txt**
```
numpy
pandas
matplotlib
tensorflow
scikit-learn
requests
```

### 3️⃣ Set Up Tiingo API Key *(Optional)*
If using Tiingo API:
```python
import os
os.environ['TIINGO_API_KEY'] = "YOUR_TIINGO_API_KEY"
```
Otherwise, place your **AAPL.csv** file in the root folder.

---

## 📊 Results

### **1. Apple Stock Price Trend**
![Stock Trend](Screenshot%202025-09-07%20085824.png)

---

### **2. Model Loss During Training**
![Model Loss](Screenshot%202025-09-07%20085900.png)

---

### **3. Actual vs Predicted Stock Prices**
![Predictions](Screenshot%202025-09-07%20085934.png)

---

## 📌 How to Run
```bash
jupyter notebook StockMarketPredictionAndForecastingUsingStackedLSTM.ipynb
```

---

## 📜 Project Structure
```
Stock-Market-Prediction/
├── AAPL.csv
├── StockMarketPredictionAndForecastingUsingStackedLSTM.ipynb
├── Screenshot 2025-09-07 085824.png
├── Screenshot 2025-09-07 085900.png
├── Screenshot 2025-09-07 085934.png
└── README.md
```

---

## 📢 Future Enhancements
- Use **GRU** and **Transformer-based models** for better accuracy.
- Deploy the model as a **Flask / FastAPI app**.
- Integrate **live stock price prediction**.

---

## 👨‍💻 Author
**Shiva**  
- 🔗 [LinkedIn](https://www.linkedin.com/)
- 🐙 [GitHub](https://github.com/)
