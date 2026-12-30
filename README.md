# Personal Hedge Fund — Live Paper Desks Dashboard

Static, read-only dashboard for two **PAPER-ONLY** desks. No trading code, no keys, no sign-ins.

- **Live prices** are fetched by your browser every 8 seconds straight from public market APIs:
  - Hyperliquid desk: Hyperliquid public info API (`allMids`, and `allMids` with `dex: "xyz"` for the stock/gold perps).
  - Alpaca/US desk crypto (BTC/USD, ETH/USD, SOL/USD): Alpaca keyless crypto quotes.
  - Alpaca/US desk stocks and GLD: CNBC public quotes.
  - If a live fetch fails, the row falls back to the desk's last recorded price, labeled "from desk feed".
- **Desk state** (balances, positions, trades, idea counts, feed health, recent price history) comes from `data/snapshot.json`, which is pushed from the fund's computer on a schedule. The page reloads it every 60 seconds.

Files: `index.html`, `data/snapshot.json`, `.nojekyll`.
