# 📈 Trading Volume Anomaly Detection
**Portfolio Project 01 | Data Analyst | MIFX-aligned**

## 🎯 Business Question
Which trading sessions had abnormally high or low volume activity, and which stocks were most affected?

## 🔍 Methods Used

| Method    | Threshold       | Use Case                         |
|-----------|-----------------|----------------------------------|
| Z-Score   | \|z\| > 3.0     | Normally distributed data        |
| IQR Fence | 1.5 × IQR rule  | Skewed / non-normal distributions|

High-confidence anomalies = flagged by **both** methods.

## 📊 Key Findings

- Analyzed **851,243** daily trading records across **5 stocks** (BAC, AAPL, F, GE, MSFT)
- Detected **47 high-confidence anomalies** (flagged by both Z-Score and IQR methods)
- **GE** showed the highest anomaly rate at **0.85%** of its trading sessions
- **F (Ford)** had the most IQR-flagged anomalies (30) with a **0.68%** high-confidence rate
- **AAPL** was the most stable, with just **1 high-confidence anomaly** (0.06% rate)
- Volume was log-transformed before detection to normalize the heavily right-skewed distribution

### Anomaly Summary by Symbol

| Symbol | Total Records | Z-Score Anomalies | IQR Anomalies | High-Confidence | Anomaly Rate |
|--------|--------------|-------------------|---------------|-----------------|--------------|
| AAPL   | 1,762        | 1                 | 2             | 1               | 0.06%        |
| BAC    | 1,762        | 6                 | 12            | 6               | 0.34%        |
| F      | 1,762        | 12                | 30            | 12              | 0.68%        |
| GE     | 1,762        | 15                | 26            | 15              | 0.85%        |
| MSFT   | 1,762        | 13                | 19            | 13              | 0.74%        |

## 🛠 Tech Stack
- Python 3.10+
- Pandas, NumPy, SciPy
- Matplotlib, Seaborn

## 📁 Project Structure
```
trading-anomaly-detection/
├── data/
│   └── prices.csv
├── notebooks/
│   └── trading_anomaly_detection.ipynb
├── outputs/
│   ├── 01_volume_distribution.png
│   ├── 02_zscore_anomalies.png
│   ├── 03_anomaly_timeline.png
│   └── 04_dayofweek_heatmap.png
└── README.md
```

## ▶️ How to Run
```bash
git clone https://github.com/yourusername/trading-anomaly-detection
cd trading-anomaly-detection
pip install -r requirements.txt
jupyter notebook notebooks/trading_anomaly_detection.ipynb
```

## 📌 Limitations & Next Steps
- Dataset is daily OHLCV data (not hourly) — anomaly timing analysis uses day-of-week instead of intraday hours
- Currently univariate (volume only) — next: add price movement signals
- Analysis is scoped to top 5 symbols by total volume; lower-volume tickers excluded
- Could integrate real market event data (earnings, macro announcements) for anomaly correlation
- BigQuery version planned for scalability
