🚀 NEW README (COPY & PASTE INTO GITHUB)
# 📊 AI Stock Dashboard (Validated + Cloud Optimized)

An advanced AI-powered stock analysis dashboard built with Streamlit, designed for real-time insights, low-cost cloud deployment, and robust user input validation.

---

## 🚀 Features

### ⚡ Technical Analysis Engine
- Real-time stock data via `yfinance`
- 5-day vs 20-day moving average crossover
- Automatic BUY / SELL / HOLD signals
- Instant technical ranking system

---

### 🧠 AI-Powered Market Intelligence
- Pulls latest news headlines for each stock
- AI analyzes:
  - Sentiment (Bullish / Bearish / Neutral)
  - Confidence level
  - Short explanation
- On-demand AI execution (cost-efficient)
- AI results cached for 15 minutes

---

### ✅ Smart Ticker Validation (NEW)
- Detects invalid ticker symbols (e.g., `APPL`)
- Displays clear error messages:

⚠️ Invalid ticker(s): APPL

- Automatically excludes bad tickers from analysis
- Prevents crashes and bad data inputs

---

### ✏️ Dynamic Ticker Management
- Editable ticker input bar
- Preloaded defaults: `AAPL`, `TSLA`, `MSFT`
- Add, remove, or fully replace tickers
- Duplicate tickers automatically removed

---

### 🔄 Cloud Performance Optimization
- Stock data cached (5 minutes)
- AI results cached (15 minutes)
- Auto-refresh every 5 minutes
- Designed to avoid API rate limits (cloud-safe)

---

### 🔍 Flexible Analysis Modes
- Analyze individual stocks
- Analyze all stocks at once
- Persistent AI results (no disappearing on refresh)
- AI freshness countdown timer

---

## 🧠 How It Works

### Technical Score
Each stock is evaluated based on:
- Trend (Bullish / Bearish)
- Signal (Moving average crossover)
- Weighted scoring system

---

### AI Sentiment Score
AI evaluates:
- News tone
- Market sentiment
- Confidence level

---

### Final Ranking Model

40% Trend + 30% Signal + 30% AI Sentiment


---

## ⚙️ Requirements


streamlit
yfinance
feedparser
pandas
openai
streamlit-autorefresh
