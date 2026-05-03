# **📈 NLP-Driven RL Trading Platform**

## **📌 Project Overview**

In the complex world of quantitative finance, relying solely on historical price data is no longer sufficient. To tackle this, I developed a **Full-Stack NLP-Driven Reinforcement Learning Trading Platform**—an "AI trading sandbox" that seamlessly fuses financial news sentiment with technical indicators to make automated trading decisions.

This project is built from scratch with a rigorous Offline (heavy training) / Online (lightning-fast inference) architecture. By isolating intensive model training from the presentation layer, the Streamlit-based frontend achieves near-instantaneous responsiveness during live demonstrations, fetching pre-computed sentiment scores and executing the trained DQN model in real-time.

## **📁 Project Structure**

```
.
├── app.py                  # Main Streamlit dashboard application (Online Inference)
├── config.json             # Global configuration and database credentials
├── data_ingestion/         # Scripts for yfinance and historical news scraping
├── nlp_pipeline/           # FinBERT sentiment analysis & text preprocessing
├── rl_engine/              # Custom PyTorch RL components (Strictly NO stable-baselines3)
│   ├── environment.py      # Custom stock trading env with MDD penalty
│   └── ultimate_dqn.py     # Neural network architecture with 1D SE-Block & GLU
├── explainability/         # SHAP analysis and attention weight extraction scripts
├── requirements.txt        # Project dependencies
└── README.md               # Project documentation
```

## **✨ Key Features**

- **Custom RL Trading Engine:** A completely hand-written PyTorch Deep Q-Network (DQN) navigating an 8-dimensional state space (Price, MA50, MA200, RSI, MACD, Position, Cash, Sentiment Score).
- **Interactive Web Dashboard:** A high-performance Streamlit frontend featuring interactive K-line charts, sentiment histograms, AI action markers (Buy/Sell/Hold arrows), and real-time equity curves.
- **Cloud Data Integration:** Seamless integration with Supabase (Cloud PostgreSQL) for robust, centralized storage of news, market data, and trading logs.
- **Strict Avoidance of Look-ahead Bias:** Engineered to ensure all features (including moving averages and NLP scores) are strictly computed using T−1 data to simulate a realistic trading environment.

## **🧠 Algorithmic Architecture & Innovations**

To elevate the trading agent beyond a standard black-box model, I designed a hybrid "White-Box" engine featuring three major architectural innovations:

### **1. Risk-Aware Reward Mechanism (Financial Risk Control)**

- **Approach:** Redesigned the RL reward function (Reward Shaping) by introducing a dynamic Maximum Drawdown (MDD) penalty.
- **Tech:** The reward formula applies a squared penalty when the drawdown exceeds a safe tolerance threshold (τ=5%). This forces the intelligent agent to learn "defensive cash holding" during extreme market crashes rather than risking liquidation.

### **2. Network Architecture Innovation (Ultimate_DQN)**

- **Approach:** Upgraded the traditional DQN with advanced mechanisms widely used in Large Language Models (LLMs) to filter market noise and prevent feature overfitting.
- **Tech:** Replaced standard ReLU activations with **Gated Linear Units (GLU)**. Additionally, implemented a **Lightweight 1D Squeeze-and-Excitation (SE) Block**. This attention mechanism acts as a dynamic "volume knob"—amplifying the NLP sentiment score during breaking news while suppressing lagging technical indicators.

### **3. Explainable AI & White-Box Evaluation (XAI)**

- **Approach:** Proved the alpha contribution of the NLP factor through dual post-hoc attribution, overcoming the "black-box" stigma of deep learning.
- **Tech:** 1. **Internal:** Extracted real-time `attention_weights` from the 1D SE-Block to plot a live "Attention Surge Curve" on the dashboard during major news events. 2. **External:** Utilized Cooperative Game Theory via **SHAP** (SHapley Additive exPlanations) to generate Summary and Force Plots, mathematically proving the NLP factor's positive impact on excess returns.

## **🛠️ Tech Stack**

- **Language:** Python 3.10+
- **Frontend & Visualization:** Streamlit (Interactive Dashboard)
- **Deep Learning Framework:** PyTorch (FinBERT & Custom Ultimate_DQN)
- **Natural Language Processing:** FinBERT (Financial Sentiment Analysis)
- **Database:** Supabase (PostgreSQL via Python API)
- **Data Ingestion:** yfinance, BeautifulSoup (Web Scraping)
- **Explainable AI (XAI):** SHAP

## **⚙️ Installation & Usage**

1. **Clone the repository:**

   ```
   git clone [https://github.com/61ROAD/NLP-Driven-RL-Trading-Platform.git](https://github.com/61ROAD/NLP-Driven-RL-Trading-Platform.git)
   cd NLP-Driven-RL-Trading-Platform
   ```
2. **Configure Python virtual environment and install dependencies:**

   ```
   python -m venv venv
   source venv/bin/activate  # On Windows use `venv\Scripts\activate`
   pip install -r requirements.txt
   ```
3. **Database Configuration:** Set up your Supabase project and add your database credentials to the `.env` or `config.json` file.
4. **Run the Dashboard (Local Demo):**

   ```
   streamlit run app.py
   ```