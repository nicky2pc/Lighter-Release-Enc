# ⚡️ Lighter Dex Bot

A robust Python trading bot for the **Lighter Dex** platform, supporting both **independent trading accounts** and **hedge pairs**, with automated position management, leverage control, and retry logic.

---

## 🔧 Configuration

All settings are located in `config.py`.

### ⚙️ Configurable Parameters in `config.py`

* **SOFT SETTINGS**

  * `SHUFFLE_WALLETS`: Randomize account order at startup.
  * `HEDGE_MODE`: Enable hedge mode (pairs of accounts trading LONG/SHORT).
  * `TIME_SHIFT`: Delay between account launches (seconds).
  * `TRADES_PER_ACCOUNT`: Number of trades per account.
  * `COLLATERAL_USD`: Trade size range in USD.
  * `LEVERAGE`: Leverage range.
  * `SLIPPAGE`: Allowed slippage for orders.
  * `HOLD_TIME`: Time to hold positions (seconds).
  * `DELAY_BETWEEN_TRADES`: Delay between sequential trades.
  * `POSITION_CHECK_INTERVAL`: Interval for monitoring hedge positions.
* **TICKERS**: List of symbols available for trading.
* **SHORT_CHANCE**: Chance (%) of opening a short position in independent mode.

> Adjust these parameters to match your trading strategy and risk management.

---

## 📁 File Structure

```
lighter_bot/
├── config/
│   ├── accounts.txt     # <API_SECRET>|<ADDRESS>|<API_INDEX> (one per line)
│   └── proxies.txt      # name:pass@ip:port (one per line)
│
├── src/
│   ├── __init__.py
│   ├── trader.py         # Core trader logic (connect, open/close positions)
│   ├── strategy.py       # Trading strategies (basic + hedge)
│   ├── utils.py          # Config parsing, logging, proxy helpers
│   └── interface.py      # Startup screen, terminal UI
│
├── logs/
│   └── bot.log           # Log file for all bot operations
│
├── main.py               # Entry point for running the bot
├── get_markets.py        # Get trading pairs
├── config.py             # Settings, constants, and environment parser
├── requirements.txt      # Python dependencies
└── .gitignore            # Exclude logs, .env, __pycache__, etc.
```

---

## 🚀 Quickstart

0. **Activate Virtual Environment** (optional but recommended):

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
```

1. **Install Dependencies:**

```bash
pip install -r requirements.txt
```

2. **Prepare Configuration (`config/accounts.txt`, `config/proxies.txt`, `.env`):**

   * Accounts: L1 addresses or private keys (one per line).
   * Proxies: `user:pass@ip:port` or leave blank if not used.
   * .env: Lighter Dex API keys, RPC endpoints, or other secrets.

3. **Run the Bot:**

```bash
python main.py
```
or
```bash
python get_lighter_markets.py
```

> The bot will load accounts, shuffle them if configured, and run either **independent trading mode** or **hedge mode** depending on `HEDGE_MODE`.

---

## ⚡ Features

* Independent mode: multiple accounts trade individually with random tickers, size, leverage, and hold times.
* Hedge mode: pairs of accounts open LONG/SHORT trades with automatic monitoring and risk balancing.
* Automatic retry logic on network/API failures.
* Full logging to `logs/bot.log` with timestamps and trade details.
* Configurable delays to prevent rate-limit errors.
* Randomized trade parameters for more natural trading patterns.

---

## 🧠 About

Built with ❤️ by **CF** & **FortoClub** — a collaboration by builders for builders.

