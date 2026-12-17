<h1 align="center">Awesome Trading Tools</h1>

<p align="center"><img src="assets/banner.png" alt="Awesome Trading Tools" width="100%"></p>

<p align="center">
<a href="https://awesome.re"><img src="https://awesome.re/badge.svg" alt="Awesome"></a>
<img src="https://img.shields.io/badge/PRs-welcome-brightgreen" alt="PRs welcome">
<img src="https://img.shields.io/badge/license-CC0--1.0-blue" alt="License CC0 1.0">
<a href="https://github.com/devanasolver/awesome-trading-tools/commits/main"><img src="https://img.shields.io/github/last-commit/devanasolver/awesome-trading-tools" alt="Last commit"></a>
</p>

<p align="center">
<a href="https://github.com/devanasolver"><img src="https://img.shields.io/badge/Follow-@devanasolver-181717?style=for-the-badge&logo=github" alt="Follow on GitHub"></a>
<a href="https://github.com/devanasolver/awesome-trading-tools/stargazers"><img src="https://img.shields.io/github/stars/devanasolver/awesome-trading-tools?style=for-the-badge&logo=github&label=Star%20this%20list" alt="Star this list"></a>
<a href="https://buymeacoffee.com/isaac49"><img src="https://img.shields.io/badge/Buy%20me%20a%20coffee-isaac49-ffdd00?style=for-the-badge&logo=buymeacoffee&logoColor=black" alt="Buy me a coffee"></a>
</p>

> Open-source libraries, bots, backtesters, data tools and AI agents for trading stocks, futures, forex and crypto. Every entry shows its license.

> This list is a software index, not financial advice. Trading can lose all your money.

**Rules of this list:** every repo exists, is public, is not archived, states a license and has had a commit in the last year. One plain sentence each. Star counts and claims are the authors' own, we did not test every tool. Checked 2026-10-18. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Contents

- [Trading bots and frameworks](#trading-bots-and-frameworks)
- [Backtesting and research](#backtesting-and-research)
- [Exchange and broker libraries](#exchange-and-broker-libraries)
- [Market data and downloaders](#market-data-and-downloaders)
- [Technical analysis and indicators](#technical-analysis-and-indicators)
- [Portfolio, risk and performance](#portfolio-risk-and-performance)
- [Machine learning and AI for trading](#machine-learning-and-ai-for-trading)
- [Research platforms and terminals](#research-platforms-and-terminals)
- [Crypto, DeFi and on-chain](#crypto-defi-and-on-chain)
- [How to choose](#how-to-choose)
- [Contributing](#contributing)

## Trading bots and frameworks

Run strategies live or on paper, with exchange connections built in.

- [coding-kitties/investing-algorithm-framework](https://github.com/coding-kitties/investing-algorithm-framework) ![stars](https://img.shields.io/github/stars/coding-kitties/investing-algorithm-framework?style=flat&label=%E2%98%85) - Framework for quantitative trading. _(Apache-2.0)_
- [Drakkar-Software/OctoBot](https://github.com/Drakkar-Software/OctoBot) ![stars](https://img.shields.io/github/stars/Drakkar-Software/OctoBot?style=flat&label=%E2%98%85) - Free open source crypto trading bot to automate AI, Grid, DCA and TradingView strategies on Binance, Hyperliquid and 15+ exchanges. _(GPL-3.0)_
- [fabston/TradingView-Webhook-Bot](https://github.com/fabston/TradingView-Webhook-Bot) ![stars](https://img.shields.io/github/stars/fabston/TradingView-Webhook-Bot?style=flat&label=%E2%98%85) - Forward TradingView alerts to Telegram, Discord, Slack and email. _(MIT)_
- [freqtrade/freqtrade](https://github.com/freqtrade/freqtrade) ![stars](https://img.shields.io/github/stars/freqtrade/freqtrade?style=flat&label=%E2%98%85) - Free, open source crypto trading bot. _(GPL-3.0)_
- [freqtrade/freqtrade-strategies](https://github.com/freqtrade/freqtrade-strategies) ![stars](https://img.shields.io/github/stars/freqtrade/freqtrade-strategies?style=flat&label=%E2%98%85) - Sample strategies for Freqtrade. For learning, not a promise of profit. _(GPL-3.0)_
- [Haehnchen/crypto-trading-bot](https://github.com/Haehnchen/crypto-trading-bot) ![stars](https://img.shields.io/github/stars/Haehnchen/crypto-trading-bot?style=flat&label=%E2%98%85) - Cryptocurrency trading bot in javascript for Bitfinex, Bitmex, Binance, Bybit. _(MIT)_
- [hummingbot/hummingbot](https://github.com/hummingbot/hummingbot) ![stars](https://img.shields.io/github/stars/hummingbot/hummingbot?style=flat&label=%E2%98%85) - Open-source framework for market making and automated trading bots on crypto exchanges. _(Apache-2.0)_
- [iterativv/NostalgiaForInfinity](https://github.com/iterativv/NostalgiaForInfinity) ![stars](https://img.shields.io/github/stars/iterativv/NostalgiaForInfinity?style=flat&label=%E2%98%85) - Large community strategy for the Freqtrade bot. _(GPL-3.0)_
- [jesse-ai/jesse](https://github.com/jesse-ai/jesse) ![stars](https://img.shields.io/github/stars/jesse-ai/jesse?style=flat&label=%E2%98%85) - An advanced crypto trading bot written in Python. _(MIT)_
- [Lumiwealth/lumibot](https://github.com/Lumiwealth/lumibot) ![stars](https://img.shields.io/github/stars/Lumiwealth/lumibot?style=flat&label=%E2%98%85) - Python library for backtesting and live trading of stocks, options, crypto and futures with several brokers. _(GPL-3.0)_
- [nautechsystems/nautilus_trader](https://github.com/nautechsystems/nautilus_trader) ![stars](https://img.shields.io/github/stars/nautechsystems/nautilus_trader?style=flat&label=%E2%98%85) - Production-grade Rust-native trading engine with deterministic event-driven architecture. _(LGPL-3.0)_
- [Nyria-LLC/tradingview-webhook-trading-bot](https://github.com/Nyria-LLC/tradingview-webhook-trading-bot) ![stars](https://img.shields.io/github/stars/Nyria-LLC/tradingview-webhook-trading-bot?style=flat&label=%E2%98%85) - Self-hosted FastAPI bot that turns TradingView webhook alerts into stock and ETF orders at Alpaca, Tradier, tastytrade or Charles Schwab; dry run by default; needs your own broker keys (by the author). _(MIT)_
- [QuantConnect/Lean](https://github.com/QuantConnect/Lean) ![stars](https://img.shields.io/github/stars/QuantConnect/Lean?style=flat&label=%E2%98%85) - Event-driven trading engine in C# and Python for research, backtesting and live trading. _(Apache-2.0)_
- [Superalgos/Superalgos](https://github.com/Superalgos/Superalgos) ![stars](https://img.shields.io/github/stars/Superalgos/Superalgos?style=flat&label=%E2%98%85) - Free, open-source crypto trading bot, automated bitcoin / cryptocurrency trading software, algorithmic trading bots. _(Apache-2.0)_
- [vnpy/vnpy](https://github.com/vnpy/vnpy) ![stars](https://img.shields.io/github/stars/vnpy/vnpy?style=flat&label=%E2%98%85) - Python framework for building quant trading systems, popular in Asian markets. _(MIT)_

## Backtesting and research

Test an idea on past data before you risk money.

- [cuemacro/finmarketpy](https://github.com/cuemacro/finmarketpy) ![stars](https://img.shields.io/github/stars/cuemacro/finmarketpy?style=flat&label=%E2%98%85) - Python library for backtesting trading strategies & analyzing financial markets (formerly pythalesians). _(Apache-2.0)_
- [fasiondog/hikyuu](https://github.com/fasiondog/hikyuu) ![stars](https://img.shields.io/github/stars/fasiondog/hikyuu?style=flat&label=%E2%98%85) - An open-source, high-performance quantitative trading framework in C++/Python focused on strategy analysis. _(Apache-2.0)_
- [fbertram/TuringTrader](https://github.com/fbertram/TuringTrader) ![stars](https://img.shields.io/github/stars/fbertram/TuringTrader?style=flat&label=%E2%98%85) - The Open-Source Backtesting Engine/ Trading Simulator by Bertram Enterprises. _(AGPL-3.0)_
- [kernc/backtesting.py](https://github.com/kernc/backtesting.py) ![stars](https://img.shields.io/github/stars/kernc/backtesting.py?style=flat&label=%E2%98%85) - Small Python library for backtesting trading strategies with a simple API. _(AGPL-3.0)_
- [nkaz001/hftbacktest](https://github.com/nkaz001/hftbacktest) ![stars](https://img.shields.io/github/stars/nkaz001/hftbacktest?style=flat&label=%E2%98%85) - Free, open source, a high frequency trading and market making backtesting and trading bot, which accounts for limit orders. _(MIT)_
- [pmorissette/bt](https://github.com/pmorissette/bt) ![stars](https://img.shields.io/github/stars/pmorissette/bt?style=flat&label=%E2%98%85) - Flexible Python backtesting framework for portfolio strategies. _(MIT)_
- [polakowo/vectorbt](https://github.com/polakowo/vectorbt) ![stars](https://img.shields.io/github/stars/polakowo/vectorbt?style=flat&label=%E2%98%85) - Fast Python library for testing many strategies at once with vectorized backtests. _(check repo)_
- [stefan-jansen/zipline-reloaded](https://github.com/stefan-jansen/zipline-reloaded) ![stars](https://img.shields.io/github/stars/stefan-jansen/zipline-reloaded?style=flat&label=%E2%98%85) - Maintained fork of the Zipline backtesting engine. _(Apache-2.0)_

## Exchange and broker libraries

Unified APIs for exchanges and brokers.

- [alpacahq/alpaca-py](https://github.com/alpacahq/alpaca-py) ![stars](https://img.shields.io/github/stars/alpacahq/alpaca-py?style=flat&label=%E2%98%85) - Official Python SDK for Alpaca stock and crypto trading and market data. _(Apache-2.0)_
- [ccxt/ccxt](https://github.com/ccxt/ccxt) ![stars](https://img.shields.io/github/stars/ccxt/ccxt?style=flat&label=%E2%98%85) - Unified API for more than 100 crypto exchanges, in JavaScript, Python, PHP, C# and Go. _(MIT)_
- [ib-api-reloaded/ib_async](https://github.com/ib-api-reloaded/ib_async) ![stars](https://img.shields.io/github/stars/ib-api-reloaded/ib_async?style=flat&label=%E2%98%85) - Python framework for Interactive Brokers, successor to ib_insync. _(BSD-2-Clause)_
- [JKorf/Binance.Net](https://github.com/JKorf/Binance.Net) ![stars](https://img.shields.io/github/stars/JKorf/Binance.Net?style=flat&label=%E2%98%85) - C#/.NET client library for the Binance.com cryptocurrency exchange REST and WebSocket APIs, supporting Spot and Futures trading. _(MIT)_
- [JKorf/CryptoExchange.Net](https://github.com/JKorf/CryptoExchange.Net) ![stars](https://img.shields.io/github/stars/JKorf/CryptoExchange.Net?style=flat&label=%E2%98%85) - Base library for building clients for crypto exchange APIs in .NET. _(MIT)_
- [pmxt-dev/pmxt](https://github.com/pmxt-dev/pmxt) ![stars](https://img.shields.io/github/stars/pmxt-dev/pmxt?style=flat&label=%E2%98%85) - CCXT for prediction markets. PMXT is a unified API for trading on Polymarket, Kalshi, and more. _(MIT)_
- [sammchardy/python-binance](https://github.com/sammchardy/python-binance) ![stars](https://img.shields.io/github/stars/sammchardy/python-binance?style=flat&label=%E2%98%85) - Python wrapper for the Binance exchange REST and WebSocket APIs. _(MIT)_
- [tardis-dev/tardis-node](https://github.com/tardis-dev/tardis-node) ![stars](https://img.shields.io/github/stars/tardis-dev/tardis-node?style=flat&label=%E2%98%85) - Convenient access to tick-level real-time and historical cryptocurrency market data via Node.js. _(MPL-2.0)_

## Market data and downloaders

Prices, fundamentals, order books and on-chain data.

- [defeat-beta/defeatbeta-api](https://github.com/defeat-beta/defeatbeta-api) ![stars](https://img.shields.io/github/stars/defeat-beta/defeatbeta-api?style=flat&label=%E2%98%85) - An open-source alternative to Yahoo Finance's market data APIs with higher reliability. _(Apache-2.0)_
- [JerBouma/FinanceDatabase](https://github.com/JerBouma/FinanceDatabase) ![stars](https://img.shields.io/github/stars/JerBouma/FinanceDatabase?style=flat&label=%E2%98%85) - Database of financial symbols and categories for equities, ETFs, funds and more. _(MIT)_
- [JerBouma/FinanceToolkit](https://github.com/JerBouma/FinanceToolkit) ![stars](https://img.shields.io/github/stars/JerBouma/FinanceToolkit?style=flat&label=%E2%98%85) - Transparent and Efficient Financial Analysis. _(MIT)_
- [openbq-org/OpenBB](https://github.com/openbq-org/OpenBB) ![stars](https://img.shields.io/github/stars/openbq-org/OpenBB?style=flat&label=%E2%98%85) - Open data platform for analysts, quants and AI agents, with many data sources behind one interface. _(check repo)_
- [pydata/pandas-datareader](https://github.com/pydata/pandas-datareader) ![stars](https://img.shields.io/github/stars/pydata/pandas-datareader?style=flat&label=%E2%98%85) - Pull remote data sources such as FRED into pandas. _(check repo)_
- [questdb/questdb](https://github.com/questdb/questdb) ![stars](https://img.shields.io/github/stars/questdb/questdb?style=flat&label=%E2%98%85) - Fast open-source time-series database, often used for tick and market data. _(Apache-2.0)_
- [ranaroussi/yfinance](https://github.com/ranaroussi/yfinance) ![stars](https://img.shields.io/github/stars/ranaroussi/yfinance?style=flat&label=%E2%98%85) - Download Yahoo Finance market data in Python. For personal use, check Yahoo's terms. _(Apache-2.0)_

## Technical analysis and indicators

Indicator libraries and charting.

- [bukosabino/ta](https://github.com/bukosabino/ta) ![stars](https://img.shields.io/github/stars/bukosabino/ta?style=flat&label=%E2%98%85) - Technical Analysis Library using Pandas and Numpy. _(MIT)_
- [cinar/indicator](https://github.com/cinar/indicator) ![stars](https://img.shields.io/github/stars/cinar/indicator?style=flat&label=%E2%98%85) - High-performance technical analysis indicators and backtesting framework in Go. _(AGPL-3.0)_
- [TA-Lib/ta-lib](https://github.com/TA-Lib/ta-lib) ![stars](https://img.shields.io/github/stars/TA-Lib/ta-lib?style=flat&label=%E2%98%85) - Technical analysis library: indicators and candlestick patterns, batch and streaming, native in C, Rust, Java, C#. _(BSD-3-Clause)_
- [TA-Lib/ta-lib-python](https://github.com/TA-Lib/ta-lib-python) ![stars](https://img.shields.io/github/stars/TA-Lib/ta-lib-python?style=flat&label=%E2%98%85) - Python wrapper for TA-Lib. _(BSD-2-Clause)_
- [ta4j/ta4j](https://github.com/ta4j/ta4j) ![stars](https://img.shields.io/github/stars/ta4j/ta4j?style=flat&label=%E2%98%85) - A Java library for technical analysis. _(check repo)_
- [tradingview/lightweight-charts](https://github.com/tradingview/lightweight-charts) ![stars](https://img.shields.io/github/stars/tradingview/lightweight-charts?style=flat&label=%E2%98%85) - Small, fast financial charts for the web from TradingView. _(Apache-2.0)_

## Portfolio, risk and performance

Optimize allocation and measure results.

- [cvxgrp/cvxportfolio](https://github.com/cvxgrp/cvxportfolio) ![stars](https://img.shields.io/github/stars/cvxgrp/cvxportfolio?style=flat&label=%E2%98%85) - Portfolio optimization and back-testing. _(GPL-3.0)_
- [dcajasn/Riskfolio-Lib](https://github.com/dcajasn/Riskfolio-Lib) ![stars](https://img.shields.io/github/stars/dcajasn/Riskfolio-Lib?style=flat&label=%E2%98%85) - Portfolio Optimization in Python. _(BSD-3-Clause)_
- [PyPortfolio/PyPortfolioOpt](https://github.com/PyPortfolio/PyPortfolioOpt) ![stars](https://img.shields.io/github/stars/PyPortfolio/PyPortfolioOpt?style=flat&label=%E2%98%85) - Financial portfolio optimization in python, including classical efficient frontier, Black-Litterman, Hierarchical Risk Parity. _(MIT)_
- [ranaroussi/quantstats](https://github.com/ranaroussi/quantstats) ![stars](https://img.shields.io/github/stars/ranaroussi/quantstats?style=flat&label=%E2%98%85) - Portfolio analytics for quants: performance and risk statistics with tear sheets. _(Apache-2.0)_
- [skfolio/skfolio](https://github.com/skfolio/skfolio) ![stars](https://img.shields.io/github/stars/skfolio/skfolio?style=flat&label=%E2%98%85) - Python library for portfolio optimization built on top of scikit-learn. _(BSD-3-Clause)_
- [stefan-jansen/pyfolio-reloaded](https://github.com/stefan-jansen/pyfolio-reloaded) ![stars](https://img.shields.io/github/stars/stefan-jansen/pyfolio-reloaded?style=flat&label=%E2%98%85) - Maintained fork of Pyfolio for performance and risk analysis of trading strategies. _(Apache-2.0)_

## Machine learning and AI for trading

Research code, models and LLM agents for markets. Results are not a promise of profit.

- [AI4Finance-Foundation/FinGPT](https://github.com/AI4Finance-Foundation/FinGPT) ![stars](https://img.shields.io/github/stars/AI4Finance-Foundation/FinGPT?style=flat&label=%E2%98%85) - Open-source financial large language models and tools. _(MIT)_
- [AI4Finance-Foundation/FinRL](https://github.com/AI4Finance-Foundation/FinRL) ![stars](https://img.shields.io/github/stars/AI4Finance-Foundation/FinRL?style=flat&label=%E2%98%85) - Deep reinforcement learning library for automated trading research. _(MIT)_
- [asavinov/intelligent-trading-bot](https://github.com/asavinov/intelligent-trading-bot) ![stars](https://img.shields.io/github/stars/asavinov/intelligent-trading-bot?style=flat&label=%E2%98%85) - Intelligent Trading Bot: Automatically generating signals and trading based on machine learning and feature engineering. _(MIT)_
- [je-suis-tm/quant-trading](https://github.com/je-suis-tm/quant-trading) ![stars](https://img.shields.io/github/stars/je-suis-tm/quant-trading?style=flat&label=%E2%98%85) - Python quantitative trading strategies including VIX Calculator, Pattern Recognition, Commodity Trading Advisor, Monte Carlo. _(Apache-2.0)_
- [microsoft/qlib](https://github.com/microsoft/qlib) ![stars](https://img.shields.io/github/stars/microsoft/qlib?style=flat&label=%E2%98%85) - AI-oriented quant research platform from Microsoft, from data to backtests. _(MIT)_
- [stefan-jansen/machine-learning-for-trading](https://github.com/stefan-jansen/machine-learning-for-trading) ![stars](https://img.shields.io/github/stars/stefan-jansen/machine-learning-for-trading?style=flat&label=%E2%98%85) - Code for the book Machine Learning for Algorithmic Trading. _(MIT)_
- [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) ![stars](https://img.shields.io/github/stars/TauricResearch/TradingAgents?style=flat&label=%E2%98%85) - Multi-agent LLM framework that simulates a trading firm. Research use. _(Apache-2.0)_
- [zvtvz/zvt](https://github.com/zvtvz/zvt) ![stars](https://img.shields.io/github/stars/zvtvz/zvt?style=flat&label=%E2%98%85) - Modular quant framework. _(MIT)_

## Research platforms and terminals

Full desktop, web or terminal platforms for analysis.

- [AlexWan/OsEngine](https://github.com/AlexWan/OsEngine) ![stars](https://img.shields.io/github/stars/AlexWan/OsEngine?style=flat&label=%E2%98%85) - Open Source algo trading platform. _(check repo)_
- [Fincept-Corporation/FinceptTerminal](https://github.com/Fincept-Corporation/FinceptTerminal) ![stars](https://img.shields.io/github/stars/Fincept-Corporation/FinceptTerminal?style=flat&label=%E2%98%85) - FinceptTerminal is a modern finance application offering advanced market analytics, investment research, and economic data tools. _(check repo)_
- [StockSharp/StockSharp](https://github.com/StockSharp/StockSharp) ![stars](https://img.shields.io/github/stars/StockSharp/StockSharp?style=flat&label=%E2%98%85) - Algorithmic trading and quantitative trading open source platform to develop trading robots. _(check repo)_

## Crypto, DeFi and on-chain

Bots and tools that read or trade on-chain markets.

- [BowTiedDevil/degenbot](https://github.com/BowTiedDevil/degenbot) ![stars](https://img.shields.io/github/stars/BowTiedDevil/degenbot?style=flat&label=%E2%98%85) - Building blocks for Uniswap (V2, V3, V4), Curve V1, Solidly V2, Balancer V2 & Aave V3 arbitrage. _(MIT)_

## How to choose

- **Paper trade first.** Run any bot on a demo account for weeks before you use real money.
- **Past results do not predict future results.** Backtests are easy to overfit. Check for look-ahead bias and fees.
- **Read the code before you give it API keys.** Use keys with trading rights only, never withdrawal rights.
- **Check the license.** Some tools are free for personal use and paid for firms.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). One entry per pull request, plain words, real sources only.

## About

Maintained by [@devanasolver](https://github.com/devanasolver). Listings follow the rules in CONTRIBUTING.

## Sponsor me

If this list is useful, [buy me a coffee](https://buymeacoffee.com/isaac49).
