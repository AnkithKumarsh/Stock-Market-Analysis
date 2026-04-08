# 📈 Stock Market Real-Time Analysis

A data analytics project that fetches real-time stock market data using the `yfinance` API, performs technical analysis, generates trading signals, and visualizes trends using Python and Power BI.

---

## 🗂️ Project Structure

```
Real_time analysis/
├── Stock_Market_Analytics.ipynb     # Jupyter Notebook with full analysis
├── processed_stock_data.csv         # Cleaned & processed stock data
├── Stock Market Analytics Dashboard.pbix  # Power BI dashboard file
├── Dashboard.png                    # Preview of the Power BI dashboard
└── README.md                        # Project documentation
```

---

## 📌 Project Overview

This project demonstrates how to:
- Fetch **real-time stock data** (e.g., AAPL) using the `yfinance` library
- Clean and preprocess the data using `pandas`
- Calculate **technical indicators** such as:
  - **Moving Averages** (MA_7 and MA_14)
  - **Daily Returns**
  - **Volatility** (rolling standard deviation)
  - **Buy/Sell Signals** based on moving average crossover strategy
- Export processed data to CSV
- Visualize insights using a **Power BI Dashboard**

---

## 🔧 Technologies Used

| Tool / Library | Purpose |
|---|---|
| Python 3.x | Core programming language |
| `yfinance` | Fetch real-time stock market data |
| `pandas` | Data manipulation and analysis |
| Jupyter Notebook | Interactive code execution |
| Power BI | Data visualization and dashboard |

---

## 📊 Key Features

### 1. Real-Time Data Fetching
- Downloads last 1 month of daily OHLCV data for any stock ticker (default: `AAPL`)
- Uses Yahoo Finance API via `yfinance`

### 2. Technical Indicators
- **MA_7** – 7-day Simple Moving Average
- **MA_14** – 14-day Simple Moving Average
- **Daily_Return** – Day-over-day percentage change in closing price
- **Volatility** – Rolling 7-day standard deviation of daily returns

### 3. Trading Signal Generation
| Signal | Condition |
|--------|-----------|
| `1` (Buy) | MA_7 > MA_14 (short-term trending up) |
| `-1` (Sell) | MA_7 < MA_14 (short-term trending down) |
| `0` (Hold) | No clear trend |

### 4. Power BI Dashboard
An interactive dashboard (`Dashboard.png`) was built in Power BI to visualize:
- Stock price trends over time
- Moving average crossovers
- Volume analysis
- Daily return distribution

![Power BI Dashboard](Dashboard.png)

---

## 🚀 How to Run

### Prerequisites
```bash
pip install yfinance pandas
```

### Running the Notebook
1. Clone this repository:
   ```bash
   git clone https://github.com/AnkithKumarsh/Stock-Market-Analysis.git
   cd Stock-Market-Analysis
   ```
2. Open `Stock_Market_Analytics.ipynb` in Jupyter Notebook or VS Code
3. Run all cells sequentially
4. The processed data will be exported as `processed_stock_data.csv`

### Changing the Stock Symbol
In the notebook, modify the ticker symbol:
```python
stock = "AAPL"   # Change to any valid ticker (e.g., "MSFT", "GOOGL", "TSLA")
```

---

## 📁 Sample Data

The `processed_stock_data.csv` contains columns:

| Column | Description |
|--------|-------------|
| `Date` | Trading date |
| `Close` | Closing price |
| `High` | Daily high price |
| `Low` | Daily low price |
| `Open` | Opening price |
| `Volume` | Number of shares traded |
| `Daily_Return` | Percentage change in closing price |
| `MA_7` | 7-day moving average |
| `MA_14` | 14-day moving average |
| `Volatility` | 7-day rolling return std dev |
| `Signal` | 1 = Buy, -1 = Sell, 0 = Hold |

---

## 📷 Dashboard Preview

![Stock Market Analytics Dashboard](Dashboard.png)

---

## 👤 Author

**Ankith Kumar**  
📧 GitHub: [@AnkithKumarsh](https://github.com/AnkithKumarsh)

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
