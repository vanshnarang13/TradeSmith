# TradeSmith

TradeSmith is an autonomous trading platform built with AI agents, each modeled after a famous investor. They research the market, make decisions, and execute trades on their own using real-time stock data.

Each agent manages a simulated $10,000 portfolio with its own strategy. A Gradio dashboard shows portfolio performance, holdings, and trade history as it happens.

## Running locally

You'll need Python 3.12+ and API keys for Polygon and at least one LLM provider before starting.

**Clone and set up**

```bash
git clone https://github.com/vanshnarang/TradeSmith.git
cd TradeSmith
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

**Configure environment variables**

```bash
cp .env.sample .env
```

Fill in your keys. The three you need at minimum:

| Variable | Where to get it |
|---|---|
| `POLYGON_API_KEY` | [polygon.io](https://polygon.io) (free tier works) |
| `BRAVE_API_KEY` | [api.search.brave.com](https://api.search.brave.com) |
| `OPENROUTER_API_KEY` | [openrouter.ai](https://openrouter.ai) |

See `.env.sample` for the full list including optional ones for multi-model mode and push notifications.

**Initialize trader accounts**

```bash
python -m src.scripts.reset
```

This creates the SQLite database and gives each trader a $10,000 starting balance.

**Start the trading floor and dashboard**

Open two terminals:

```bash
# terminal 1 - runs agents on a schedule
python -m src.scripts.trading_floor

# terminal 2 - opens the Gradio dashboard in your browser
python -m src.app.app
```

The dashboard refreshes every 120 seconds with live P&L, holdings, and agent logs.

## The traders

| Agent | Based on | Strategy |
|---|---|---|
| Warren | Warren Buffett | Value investing, long-term holds |
| George | George Soros | Macro trading, contrarian bets |
| Ray | Ray Dalio | Risk parity, systematic diversification |
| Cathie | Cathie Wood | Disruptive tech and crypto ETFs |

## How it works

Each trader is a two-agent pair. A researcher agent pulls market data and searches the web for context. A trader agent reads that output and decides what to buy, sell, or hold. All trades go through MCP servers, keeping the trading logic separate from the LLM layer.

## Project structure

```
TradeSmith/
├── .env.sample
├── requirements.txt
└── src/
    ├── agents/traders.py          # agent logic per strategy
    ├── app/app.py                 # Gradio dashboard
    ├── clients/accounts_client.py # MCP client
    ├── config/mcp_params.py       # MCP server config
    ├── core/database.py           # SQLite (accounts, logs, cache)
    ├── models/accounts.py         # account management
    ├── models/market.py           # Polygon API integration
    ├── scripts/reset.py           # seed trader accounts
    ├── scripts/trading_floor.py   # scheduling loop
    ├── servers/accounts_server.py # buy/sell, balance tools
    ├── servers/market_server.py   # live quote tools
    ├── servers/push_server.py     # Pushover notifications
    └── utils/                     # templates, tracing, UI helpers
```
