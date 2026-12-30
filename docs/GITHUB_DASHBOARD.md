# GitHub live dashboard — how to refresh it

Dashboard repo (PUBLIC): https://github.com/leloskeelo/hedge-fund-live-dashboard
Pages URL: https://leloskeelo.github.io/hedge-fund-live-dashboard/

The repo holds only the static page (`index.html`, `README.md`, `.nojekyll`,
`.github/workflows/pages.yml`, `.github/workflows/heartbeat.yml`) and `data/snapshot.json`. No fund code, no keys.

## What is live vs snapshot
- Live in the visitor's browser (polled every 8 s, straight from public APIs):
  - Hyperliquid desk: all 9 markets (BTC, ETH, SOL + xyz:NVDA, xyz:TSLA, xyz:AAPL, xyz:MU, xyz:SP500, xyz:GOLD).
  - Alpaca/US desk: BTC/USD, ETH/USD, SOL/USD from Alpaca keyless crypto quotes; NVDA, TSLA, AAPL, MU, SPY, GLD from CNBC public quotes.
  - 1h change is computed from public candles/bars (refreshed every 60 s).
- From the snapshot: balances, equity curve, positions (qty, entry, stop), closed trades,
  idea/kill/fill counts, feed health, and the last ~120 desk price pulls (sparklines).
  Open-position uPnL and equity are recomputed in the browser from the live prices.
- If a live fetch fails, that row shows the desk's snapshot price labeled "from desk feed".
- Coinbase reference prices (BTC-USD, ETH-USD, SOL-USD) are live in the visitor's browser:
  `https://api.exchange.coinbase.com/products/<PAIR>/ticker`, polled every 8 s with the other live
  prices (CORS `Access-Control-Allow-Origin: *`). The "Reference check" cards compare them with
  each desk's crypto price and flag differences over 0.5%.
- Candles (Hyperliquid `candleSnapshot`, Coinbase public candles for US-desk crypto) and the order
  book (Hyperliquid `l2Book`, Coinbase `book?level=2`) are also live in the browser. The order book
  refreshes every 4 s, only for the selected market and only while the tab is visible.
- From the snapshot as well (added Dec 30): `references` (Robinhood quotes for NVDA, TSLA, AAPL, MU,
  SPY, GLD, plus Coinbase quotes as a fallback), per-market `vol1hUsd` (heatmap tile size), `risk`
  (risk dial), `events` (pipeline feed, last 25 per desk) and `chartMarks` (paper entry/TP/stop/exit
  markers on the candle chart). Open positions also carry `tps` and `riskUsd`.

## Refresh the snapshot (read-only on the desks)
0. Refresh the Robinhood reference quotes (READ-ONLY market data):
   1. Call the Robinhood connector (`user-Robinhood-xai`) tool `getEquityQuotes` with
      `symbols = ["NVDA", "TSLA", "AAPL", "MU", "SPY", "GLD"]`. Do NOT call any account,
      portfolio, position, order, watchlist or trading tool.
   2. For each result, take the newer of `quote.last_trade_price` (time
      `quote.venue_last_trade_time`) and `quote.last_non_reg_trade_price` (time
      `quote.venue_last_non_reg_trade_time`). Skip a symbol if `quote.has_traded` is false.
   3. Write `/workspace/hedge-fund-archive/dashboard/reference_quotes.json` as:
      ```
      {"fetchedAt": "<ISO time>",
       "quotes": [{"source": "Robinhood", "symbol": "NVDA", "price": 137.61,
                   "quoteTime": "2026-12-30T16:01:44.000000000Z"}, ...]}
      ```
      Only these fields. Never write account numbers, ids or balances into this file.
   If this step is skipped, the builder still runs and reuses whatever the file holds; the page
   then shows those quotes with their (older) quote time and marks them "older quote" after 15 min.
   Coinbase needs no connector step: the builder fetches Coinbase's public ticker itself as a fallback.
1. Build it:
   ```
   python3 /workspace/hedge-fund-archive/dashboard/push_github_snapshot.py
   ```
   It runs `dashboard_data.py`, scopes both desks to their current run (Hyperliquid week 2
   from Dec 30 08:07 CT, Alpaca/US Run 3 from Dec 30 08:33 CT), adds price history, runs a
   privacy check (fails if file paths, ticket ids, hex addresses or account-like fields appear),
   adds the reference quotes, risk figures, pipeline events and chart markers, and writes
   `/workspace/hedge-fund-archive/dashboard/github-site/data/snapshot.json`.
2. Push it with the GitHub connector (`user-GitHub-xai`):
   1. `get_file_contents` with owner=`leloskeelo`, repo=`hedge-fund-live-dashboard`,
      path=`data/snapshot.json`, ref=`refs/heads/main`. Note the blob `sha` it reports.
   2. `create_or_update_file` with owner=`leloskeelo`, repo=`hedge-fund-live-dashboard`,
      branch=`main`, path=`data/snapshot.json`, sha=<that sha>,
      content=<the full text of github-site/data/snapshot.json>,
      message=`Update desk snapshot <generatedCt>`.
   3. Check: `curl -s https://leloskeelo.github.io/hedge-fund-live-dashboard/data/snapshot.json`
      shows the new `generatedCt` (Pages/CDN can lag a minute or two).
   Only `data/snapshot.json` needs pushing on a refresh. Push `index.html` only if the page changed.
3. There is no GitHub token on the box, so a background daemon cannot push; pushes happen
   when a routine (or BOSS) runs the steps above through the connector.

## Suggested routine schedule
- Every snapshot refresh (about 6:00 AM CT and the overnight checks at 11 PM, 1 AM, 3 AM and 5 AM CT):
  do step 0 (Robinhood quotes -> reference_quotes.json), then steps 1-2.
- 8:10 AM CT dashboard refresh, and the overnight checks at 11 PM, 1 AM, 3 AM and 5 AM CT:
  run steps 1–2 after the desk checks.
- The page itself keeps prices live between pushes, so a missed push only makes balances,
  trades and counts older; the header shows the snapshot age.

## GitHub Pages status
The Pages deploy workflow failed on its first run: the workflow token is not allowed to
create the Pages site ("Resource not accessible by integration"). The owner needs to turn
Pages on once: repo → Settings → Pages → Build and deployment → Source: "Deploy from a
branch" → Branch: `main`, folder: `/ (root)` → Save. After that every push publishes
automatically within a minute or two. (Choosing Source: "GitHub Actions" also works; then
re-run the "Deploy dashboard to GitHub Pages" workflow.)

## Hourly heartbeat
- `.github/workflows/heartbeat.yml` runs every hour at minute 17 (`17 * * * *`, UTC) and can also be started manually with `workflow_dispatch`.
- The single job has a 5-minute timeout and no repository permissions. It sends a JSON POST (`{"source":"github-heartbeat"}`) to the Grok Bot routine webhook, authenticating with the encrypted GitHub Actions repository secret `GROK_ROUTINE_WEBHOOK_SECRET`. The workflow never prints the secret or the response body. It retries failures 3 times and exits successfully with a notice if the secret is not set.
- The routine restarts dead price feeds, appends a line to the private heartbeat log, rebuilds the snapshot and pushes it through the GitHub connector. It is paper-only and places no orders.
- Recommended heartbeat log format (private file `/workspace/hedge-fund-archive/heartbeat.log`): append one line per heartbeat **before** building the snapshot, for example with:
  ```
  TZ=America/Chicago date '+%Y-%m-%d %H:%M:%S CT' >> /workspace/hedge-fund-archive/heartbeat.log
  ```
  The builder publishes only that timestamp as optional `lastHeartbeatCt`, and the page shows "Last heartbeat". If the log is absent, the field is omitted. ISO timestamps with a time zone and JSON lines with a time field are also accepted.
- GitHub disables scheduled workflows in public repositories after 60 days without repository activity. Regular snapshot pushes keep the repository active. If the workflow is disabled, re-enable it from the repository's Actions tab.
- GitHub can delay scheduled runs during periods of load.

## Freshness warnings
- Snapshot older than 75 minutes: amber banner. Older than 3 hours: red banner.
- A desk whose newest price pull is more than 10 minutes older than the snapshot itself gets a red "feed stale at snapshot" badge.
- If a live browser price source has been failing for more than 60 seconds, the header shows an amber "live prices paused" pill.
- The page re-evaluates freshness every 30 seconds.

## Going live (TikTok LIVE stream mode)
Stream page: https://leloskeelo.github.io/hedge-fund-live-dashboard/live.html (also linked quietly from the dashboard footer).
It is a self-running 9:16 vertical view of the two paper desks: combined equity, then six scenes that change about every 12 seconds (Desks, Open trades, What's moving, How it works, Scoreboard, Chart), plus banners when a paper trade opens, hits a target or stops out. Key content stays out of TikTok's top, right and bottom overlays. Paper only; it reads the same snapshot and public prices as the dashboard.

Options:
- **Computer (recommended):** install TikTok LIVE Studio, set the canvas to a vertical 1080 x 1920 layout, add a Window capture or browser/web source showing https://leloskeelo.github.io/hedge-fund-live-dashboard/live.html , and size it to fill the vertical canvas. Then go live from LIVE Studio. (Going live from a computer needs TikTok LIVE access on the account.)
- **Phone:** open the link in the phone browser, keep the phone upright, and use TikTok's screen share / mobile gaming LIVE to broadcast the screen. The page scales to fit and letterboxes top and bottom on tall phones.

Useful links:
- live.html?guides=1 shows the TikTok safe zones while setting up the layout. Remove it before going live.
- live.html?scene=2 pins one scene (1 Desks, 2 Open trades, 3 What's moving, 4 How it works, 5 Scoreboard, 6 Chart).
- live.html?speed=20 changes the seconds per scene (minimum 3).
- live.html?sound=1 turns on a soft chime for trade alerts (off by default; the browser may need one click first).

The page re-reads the desk snapshot every 60 s and live prices every 8 s. If the snapshot is more than 75 minutes old, a small amber "data catching up" pill appears.
