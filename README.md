# Trading Journal

A self-hosted, single-file trading journal built for importing and analyzing Exness broker trade history. No backend, no database, no dependencies to install — it's one HTML file that runs entirely in the browser.

## What it does

- **CSV import** — drop in an Exness order history export and it auto-detects the columns (symbol, type, volume, open/close price, open/close time, commission, swap, profit), regardless of exact header naming.
- **Duplicate-safe uploads** — re-uploading the same or an updated CSV only adds genuinely new trades, matched by position/ticket ID where available.
- **Per-trade stats** — holding duration (open → close time), points/pip movement, and profit, all computed automatically.
- **Performance analytics** — net P/L, win rate, profit factor, max drawdown, best/worst trade, and win/loss streaks.
- **Visual analytics** — equity curve, P/L by symbol, P/L by hour of day (UTC), and win/loss breakdown.
- **Filters** — filter the whole journal (table + every chart) by date range, volume, symbol, or trade type.
- **Multi-account login** — separate traders can each have their own login and their own private set of trades, stored locally in the browser.
- **Backup / restore** — export your trades to a JSON file at any time, and import them back in (e.g. when moving to a new browser or device).
- **Live BTC/USD chart** — an embedded TradingView chart, defaulting to the 15-minute timeframe.

## Tech

Plain HTML, CSS, and JavaScript. No build step, no framework.

- [PapaParse](https://www.papaparse.com/) for CSV parsing
- [Chart.js](https://www.chartjs.org/) for analytics charts
- [TradingView](https://www.tradingview.com/) embedded widget for the live chart
- Browser `localStorage` for accounts and trade data — everything stays on your own device

## Running it

Just open `index.html` in a browser — locally, or hosted anywhere static files work (GitHub Pages, Netlify, your own domain, etc.).

## Data & privacy

All data is stored locally in your browser via `localStorage`. Nothing is sent to any server. This also means:
- Data lives on the specific device/browser you used to create the account — it won't automatically sync across devices.
- Use the **Export backup** button regularly, especially before clearing browser data or switching devices.
- Account passwords are hashed (SHA-256) before storage, but this is a lightweight client-side gate, not bank-grade security — don't reuse a sensitive password here.

## Roadmap

- [ ] Google Sign-In (via Firebase Auth) + Firestore, for real cross-device accounts
- [ ] Custom domain hosting
