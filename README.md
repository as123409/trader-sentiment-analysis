# 📊 Trader Behavior Analysis Under Market Sentiment

## 📌 Objective

This project analyzes how trader performance and behavior change across different market sentiment regimes (Fear vs Greed). The goals are to:

- Evaluate performance differences (PnL, win rate, loss frequency)
- Identify behavioral shifts (trade frequency, leverage proxy, long bias)
- Segment traders into behavioral archetypes
- Propose actionable strategy rules based on findings

---

# 🧠 Methodology

## 1️⃣ Data Preparation
Trade-level data was aggregated into **daily account-level metrics**.

Key engineered features:
- `daily_pnl` – total daily profit/loss per trader
- `trade_count` – number of trades per day
- `total_volume` – total traded volume (USD)
- `avg_trade_size` – leverage proxy (volume / trades)
- `win_rate` – % of profitable trades
- `long_ratio` – % of long (buy) trades

---

## 2️⃣ Sentiment-Based Analysis

Performance was grouped by market sentiment:
- Extreme Fear
- Fear
- Neutral
- Greed
- Extreme Greed

Metrics analyzed:
- Mean and median PnL
- Win rate
- Trading frequency
- Directional bias

---

## 3️⃣ Trader Segmentation

Traders were summarized at account level and segmented based on:
- Average trade size (risk proxy)
- Trade frequency
- Win rate consistency
- Average profitability

Median-based splits were used to create stable behavioral groups.

---

## 4️⃣ Behavioral Clustering (Bonus)

K-Means clustering (k=3) was applied to standardized trader features:

- avg_trade_size  
- avg_trade_count  
- overall_win_rate  
- avg_pnl  

This identified distinct trader archetypes.

---

# 📈 Key Insights

## 🔹 Insight 1 — Performance Varies by Sentiment

- Average PnL is higher during **Fear regimes** compared to Greed.
- Win rates peak during **Extreme Greed**.
- Profit distributions are right-skewed, meaning a small number of large wins drive average returns.

---

## 🔹 Insight 2 — Traders Adjust Behavior Based on Sentiment

- Trade frequency increases significantly during **Extreme Fear**.
- Long bias increases during **Greed phases**.
- Risk-taking behavior aligns strongly with sentiment extremes.

---

## 🔹 Insight 3 — Three Distinct Trader Archetypes Identified

### Cluster 0 — Consistent Active Traders
- High activity
- Highest win rate
- Strong and stable profitability

### Cluster 1 — Casual Low-Edge Traders
- Lower activity
- Lower win rate
- Moderate returns

### Cluster 2 — High-Risk Whale
- Extremely large trade sizes
- High return variability
- Significant concentration risk (single trader dominates cluster)

This demonstrates strong heterogeneity in trading styles and risk exposure.

---

# 🎯 Strategy Recommendations

## ✅ Rule 1 — Volatility-Aware Risk Control

During **Extreme Fear**, reduce leverage exposure for high-risk traders to limit downside amplification during volatility spikes.

---

## ✅ Rule 2 — Selective Aggression in Extreme Greed

Allow increased trade frequency only for high-consistency traders during **Extreme Greed**, as win rates peak in bullish momentum regimes.

---

# ⚠ Limitations

- Results are based on historical data and require out-of-sample validation.
- Clustering outcomes depend on feature selection and scaling.
- One extreme trader significantly influences distribution metrics.

---

# ▶️ How to Run

1. Install dependencies:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn