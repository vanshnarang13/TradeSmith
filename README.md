# TradeSmith

An AI-powered trading platform featuring autonomous trading agents modeled after famous investors.

## Project Structure

```
TradeSmith/
├── main.py                 # Main entry point
├── requirements.txt        # Project dependencies
├── pyproject.toml         # Project metadata
├── .env                   # Environment variables (not tracked)
└── src/                   # Source code directory
    ├── agents/            # Trading agent implementations
    │   └── traders.py     # Trader agent logic
    ├── app/               # Web application
    │   └── app.py         # Gradio UI for monitoring traders
    ├── clients/           # MCP client implementations
    │   └── accounts_client.py  # Account service client
    ├── config/            # Configuration files
    │   └── mcp_params.py  # MCP server parameters
    ├── core/              # Core functionality
    │   └── database.py    # Database operations
    ├── models/            # Data models
    │   ├── accounts.py    # Account and transaction models
    │   └── market.py      # Market data access
    ├── scripts/           # Executable scripts
    │   ├── reset.py       # Reset trader accounts
    │   └── trading_floor.py  # Main trading scheduler
    ├── servers/           # MCP server implementations
    │   ├── accounts_server.py  # Account management server
    │   ├── market_server.py    # Market data server
    │   └── push_server.py      # Push notification server
    └── utils/             # Utility functions
        ├── templates.py   # Message templates for agents
        ├── tracers.py     # Tracing and logging utilities
        └── util.py        # UI utilities (CSS, colors)
```

## Directory Organization

### `/src/agents/`
Contains the AI trading agents that make autonomous trading decisions. Each agent follows a specific investment strategy (Warren Buffett, George Soros, Ray Dalio, Cathie Wood).

### `/src/app/`
Web-based dashboard built with Gradio for monitoring trader performance in real-time.

### `/src/clients/`
MCP (Model Context Protocol) clients for interacting with various services.

### `/src/config/`
Configuration files for MCP servers and other system parameters.

### `/src/core/`
Core database functionality for persisting accounts, market data, and logs.

### `/src/models/`
Business logic and data models:
- **accounts.py**: Account management, transactions, portfolio calculations
- **market.py**: Market data retrieval using Polygon API

### `/src/scripts/`
Executable scripts:
- **reset.py**: Initialize/reset trader accounts with their strategies
- **trading_floor.py**: Main scheduler that runs traders at regular intervals

### `/src/servers/`
MCP servers exposing tools for:
- Account operations (buy/sell shares, check balance)
- Market data lookup
- Push notifications

### `/src/utils/`
Utility modules for templates, tracing, and UI components.

## Features

- AI agents that trade autonomously based on different investment strategies
- Real-time market data integration via Polygon API
- Portfolio tracking and performance monitoring
- Web-based dashboard for visualization
- MCP-based architecture for modularity
- Persistent storage for accounts and trading history

## Traders

The platform includes four AI traders, each with a unique strategy:

- **Warren (Warren Buffett)** (Patience): Value investing, long-term focus
- **George (George Soros)** (Bold): Macro trading, contrarian bets
- **Ray (Ray Dalio)** (Systematic): Risk parity, diversification
- **Cathie (Cathie Wood)** (Crypto): Disruptive innovation, crypto ETFs

Each trader uses AI to research market opportunities, analyze data, and execute trades according to their strategy.
