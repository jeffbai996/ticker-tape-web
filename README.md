# <img src="public/ticker-tape-mark.svg" width="30" height="30" alt=""> Ticker Tape Web

Ticker Tape is a keyboard-first market terminal for the browser. It brings streaming quotes, company research, a newswire and portfolio risk into one workspace. Pick a ticker and follow it from a watchlist row to a chart, an options chain or a multi-panel desk.

**[Launch the interactive demo](https://jeffbai996.github.io/ticker-tape-web/)** · [Markets](https://jeffbai996.github.io/ticker-tape-web/#/markets) · [Research](https://jeffbai996.github.io/ticker-tape-web/#/research/aapl) · [Portfolio](https://jeffbai996.github.io/ticker-tape-web/#/portfolio) · [Terminal](https://jeffbai996.github.io/ticker-tape-web/#/tools)

[![Dashboard with sector groups, sparklines, daily and 52-week ranges, relative volume and market breadth](docs/images/hero.jpeg)](https://jeffbai996.github.io/ticker-tape-web/)

The demo runs in the browser with simulated prices, positions and headlines. No sign-in is required. Live feeds, broker connections and AI are disabled.

## From the wire to the portfolio

In the sample session, Apple beats earnings estimates and still trades lower. The portfolio is up. Which holdings offset the loss?

| [Newswire](https://jeffbai996.github.io/ticker-tape-web/#/wire) | [Company research](https://jeffbai996.github.io/ticker-tape-web/#/research/aapl) |
| :---: | :---: |
| [![Simulated Apple earnings alongside filings, calls and macro releases](docs/images/wire.png)](https://jeffbai996.github.io/ticker-tape-web/#/wire) | [![Apple candlestick chart with moving averages, Bollinger bands, volume and RSI](docs/images/research.png)](https://jeffbai996.github.io/ticker-tape-web/#/research/aapl) |

Filter the wire to **earnings** to see the reported figures alongside consensus. At the `ticker>` prompt, type `AAPL` for the chart, `vs AAPL MSFT` for relative performance or `opt AAPL` for the [implied move and volatility skew](https://jeffbai996.github.io/ticker-tape-web/#/research/aapl/options).

The [portfolio](https://jeffbai996.github.io/ticker-tape-web/#/portfolio) breaks the day’s P&L down by position. In this example, gains in SPY and GLD more than cover Apple’s loss. [Risk](https://jeffbai996.github.io/ticker-tape-web/#/portfolio/risk) shows how a market selloff would change equity and available margin.

## Terminal

The [function directory](https://jeffbai996.github.io/ticker-tape-web/#/tools) accepts short codes. The public demo includes five functions.

| Function | What to look for |
| :--- | :--- |
| [`HP` Historical prices](https://jeffbai996.github.io/ticker-tape-web/#/tools/fn/hp) | Switch tickers and inspect the daily prices and volume behind the chart. |
| [`CORR` Correlations](https://jeffbai996.github.io/ticker-tape-web/#/tools/fn/corr) | Compare 60 sessions of daily returns across four stocks and two ETFs. |
| [`YC` Treasury curves](https://jeffbai996.github.io/ticker-tape-web/#/tools/fn/yc) | Overlay two yield curves three months apart and read the change at each maturity in basis points. |
| [`GF` Fundamentals](https://jeffbai996.github.io/ticker-tape-web/#/tools/fn/gf) | Compare quarterly revenue, gross margin and diluted EPS, with sequential and year-over-year changes. |
| [`DESK` Linked workspace](https://jeffbai996.github.io/ticker-tape-web/#/tools/fn/desk) | See price, fundamentals, options and data status for one ticker beside a read-only preview of the AI assistant. |

### Two screens from the full terminal

These views run in the private application. The screenshots use synthetic inputs throughout.

**`ERISK` · Earnings risk** compares the move priced into the first options expiry after a report with the stock’s past reactions. It then applies each scenario to the portfolio. In the example below, the margin cushion runs out after a 15.6% drop in Apple alone, or a 6.4% drop if the rest of the book falls with it.

![Earnings risk with illustrative option pricing, historical reactions and margin scenarios for a sample account](docs/images/earnings-risk.png)

**`POLICY` · Fed meeting path** translates monthly fed funds futures prices into rate changes implied for individual meetings. Comparing two dates shows where the market repriced the path. In this example, traders price in just 6 basis points of easing at the next meeting, but 68 basis points by December.

![Illustrative Fed meeting path with changes in basis points, two implied rate curves and the underlying monthly contracts](docs/images/fed-path.png)

## Engineering

The browser caches quotes, evaluates screening rules and draws charts. A Cloudflare Worker handles market data requests, chart caching and article extraction for the full app.

- **Quote ordering.** A [WebSocket decoder](src/lib/yahooStream.js) and [periodic snapshots](src/lib/feed.js) feed the same cache. [Event timestamps](src/lib/yahoo.js) keep a late snapshot from overwriting a newer trade.
- **Options.** The [expected move calculation](src/lib/optionsIntel.js) uses the nearest strike shared by calls and puts. Picking the strikes independently can turn a straddle into a strangle.
- **Screening.** If a stock passes every available test but its RSI hasn’t arrived, the [screener](src/lib/screenDefs.js) marks it pending and names the missing input.
- **Portfolio replay.** The [backtest](src/lib/backtest.js) applies fills on their trade dates and converts CAD and USD amounts with historical exchange rates.

The web app uses Preact, Vite, Tailwind CSS and TradingView’s Lightweight Charts. It supports English and Chinese, with additional builds for iOS and Samsung TVs.

## Repository

This is a selection of [source modules](src/) from the private application, including the [command parser](src/lib/commands.js) and [chart workbench](src/components/ChartSuite.jsx). It doesn’t build on its own. The [demo](https://jeffbai996.github.io/ticker-tape-web/) is published separately on GitHub Pages.

[Proprietary license](LICENSE).
