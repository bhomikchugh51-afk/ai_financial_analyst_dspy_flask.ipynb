📈 AI Financial Analyst (DSPy + Flask)

A small API that pulls live stock market data, computes standard financial indicators, and uses a DSPy program to generate a written analysis with a buy/hold/sell call — served over a Flask endpoint.

📋 Overview

Given a stock ticker (e.g. AAPL), this service:

Fetches recent price history
Computes key indicators (returns, volatility, moving averages)
Feeds those indicators into a DSPy-defined LLM program that produces a ~200-word written analysis and a buy / hold / sell call
Returns the result as JSON via a simple Flask API

Instead of hand-writing a prompt and parsing free-text output, this project uses DSPy to define the analysis task as a typed Signature — giving structured, predictable inputs and outputs around the LLM call.

🧠 How It Works
1. Data & Indicators

Uses yfinance to pull historical closing prices, then computes:

1-month, 6-month, and 1-year returns
Annualized volatility
50-day and 200-day simple moving averages (SMA)
2. DSPy Analysis Program

Defines a dspy.Signature (AnalystSig) that takes a ticker + indicators dict as input and outputs a written analysis and a call:

python
class AnalystSig(dspy.Signature):
    """Given a ticker and indicators, return a 200-word analysis with a buy/hold/sell call."""
    ticker: str = dspy.InputField()
    indicators: dict = dspy.InputField()
    analysis: str = dspy.OutputField()
    call: str = dspy.OutputField()  # 'buy' | 'hold' | 'sell'

A dspy.Predict module wraps this signature, so the LLM call is fully typed rather than a raw prompt string.

3. Flask API

Exposes a single endpoint:

GET /analyse?ticker=AAPL

Returns:

json
{
  "ticker": "AAPL",
  "call": "hold",
  "analysis": "..."
}
🛠️ Tech Stack
dspy — structured LLM program definition (Signatures, Modules)
yfinance — live market data
pandas / numpy — indicator computation
flask — API layer
OpenAI API (gpt-4o-mini) — underlying LLM
🚀 Getting Started
Prerequisites
Python 3.9+
An OpenAI API key
Installation
bash
git clone <your-repo-url>
cd ai-financial-analyst
pip install dspy-ai yfinance pandas numpy flask
Configuration
bash
export OPENAI_API_KEY="your-key-here"
Run

Convert the notebook logic into a .py file (or run in a notebook with a threaded server), then:

bash
flask --app app run --port 5000

Then query it:

bash
curl "http://localhost:5000/analyse?ticker=AAPL"
📁 Project Structure
├── 10_ai_financial_analyst_dspy_flask.ipynb   # Main notebook
└── README.md
⚠️ Current Status
✅ Indicator computation (returns, volatility, SMA) implemented and runnable
✅ DSPy analysis program defined and callable
✅ Flask endpoint defined
🚧 Not yet packaged as a standalone .py service — currently notebook-only, needs to be split out to run Flask outside a notebook thread
🚧 No backtesting or accuracy evaluation of the buy/hold/sell calls yet
🔭 Roadmap
 Split into a proper Flask app (app.py) for production-style deployment
 Add news headlines (via NewsAPI) as additional LLM context
 Use DSPy's MIPROv2 optimizer to improve analysis quality on a labeled dataset
 Add a lightweight React/HTMX front-end for querying tickers visually
 Backtest the buy/hold/sell calls against historical outcomes
📄 License

This project is for educational/portfolio purposes. Not financial advice — outputs are LLM-generated and unvalidated.

Built as a hands-on exploration of structured LLM programs (DSPy) applied to financial analysis.
