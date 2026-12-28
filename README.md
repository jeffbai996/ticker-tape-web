# Ticker Tape Web

A keyboard-first market terminal for the browser. Scan a watchlist by sector, follow a headline into the options chain, and see what each position added to the day’s P&L.

**[Open the interactive demo](https://jeffbai996.github.io/ticker-tape-web/)** · No sign-in. Prices, positions and headlines are simulated. Live feeds and AI are off.

[![Dashboard with sector groups, price charts, daily and 52-week ranges, relative volume and market breadth](docs/images/hero.jpeg)](https://jeffbai996.github.io/ticker-tape-web/)

## Follow a move

In the demo, Apple beats earnings estimates and still trades lower. The portfolio is up. Which holdings offset the loss?

| [Wire](https://jeffbai996.github.io/ticker-tape-web/#/wire) | [Research](https://jeffbai996.github.io/ticker-tape-web/#/research/aapl) |
| :---: | :---: |
| [![Simulated Apple earnings alongside filings, calls and macro releases](docs/images/wire.png)](https://jeffbai996.github.io/ticker-tape-web/#/wire) | [![Apple candlestick chart with moving averages, Bollinger bands, volume and RSI](docs/images/research.png)](https://jeffbai996.github.io/ticker-tape-web/#/research/aapl) |

- Filter the wire to **earnings**, then type `AAPL` at the `ticker>` prompt to open Apple’s chart.
- Try `vs AAPL MSFT` for relative performance or `opt AAPL` for the [implied move and volatility skew](https://jeffbai996.github.io/ticker-tape-web/#/research/aapl/options).
- Check each holding’s dollar contribution in the [sample portfolio](https://jeffbai996.github.io/ticker-tape-web/#/portfolio), then try a 10% market drop in [Risk](https://jeffbai996.github.io/ticker-tape-web/#/portfolio/risk).

For a wider view, [Markets](https://jeffbai996.github.io/ticker-tape-web/#/markets) puts equities, rates, commodities and FX on one board. In [Terminal](https://jeffbai996.github.io/ticker-tape-web/#/tools), see how the [Treasury curve](https://jeffbai996.github.io/ticker-tape-web/#/tools/fn/yc) shifted over three months or open [DESK](https://jeffbai996.github.io/ticker-tape-web/#/tools/fn/desk) to see one stock’s price, fundamentals, options and data status side by side.

## Inside the app

The full terminal adds live quotes and news, charts drawn from SEC filings, and an AI assistant that can read the figures on the active screen. It runs in English and Chinese, with builds for the web, iOS and Samsung TVs.

This repository contains selected modules from the private app, including the [chart workbench](src/components/ChartSuite.jsx) and [command parser](src/lib/commands.js). It doesn’t build on its own.

- The [expected move calculation](src/lib/optionsIntel.js) uses the nearest strike shared by calls and puts. Picking the strikes independently can turn a straddle into a strangle.
- [Portfolio replay](src/lib/backtest.js) converts CAD and USD trades at historical exchange rates and counts each fill only from its trade date.

Built with Preact, Vite, Tailwind CSS and TradingView’s Lightweight Charts. [Proprietary license](LICENSE).
