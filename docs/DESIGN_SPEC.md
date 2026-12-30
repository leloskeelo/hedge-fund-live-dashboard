# Dashboard design spec

Written Dec 30, 2026, before the visual redesign of `index.html`. The feed-label fix (this doc's "Desk feed" behavior) was already applied locally.

## Goals
- Turn the blocky public dashboard into a polished, modern trading terminal for two paper-trading desks.
- Make each desk's equity, profit/loss, remaining run time, and feed health readable at a glance.
- Clearly separate live browser prices from scheduled desk snapshots.
- Preserve every data source and data field. Always show PAPER ONLY. No keys, secrets, account details, private code, sign-ins, or forms.
- No horizontal page or table scrolling on mobile.

## Hard rule: organic shapes
The dashboard must feel natural and organic, with **no 90-degree angles anywhere**. Every panel, card, chip, button, badge, table container, input, and chart frame has generous rounded corners. Prefer flowing shapes: soft blob and gradient backgrounds, curved section dividers, and gently asymmetric corners. Charts and sparklines use smooth curved lines (monotone/Bezier), never stepped or jagged, with rounded line caps and joins and gradient fills. Avoid hard horizontal rules; separate content with spacing or soft fades. Keep readability and contrast high. This rule overrides any other style detail in this spec.

## Layout grid
- Current page order is defined by the later "Your trades" section (Dec 30, 2026), which takes precedence.
- Page content max width 1600px, centered, 24px side padding on desktop.
- **Desktop (≥1200px):** two equal desk columns, 20px gap, top-aligned. Each desk is one glass panel.
  - Desk title row.
  - Hero: 3 columns — Equity (1.25fr), Profit / loss (1fr), Days left (0.75fr).
  - Secondary: 2 equal columns — realized balance and desk feed.
  - Price table full width inside the desk, six columns: Market (16%), Price (17%), 1h (12%), Source (22%), Age (10%), Trend (23%).
  - Open positions.
  - Equity chart, 230px high.
  - Recent closed trades.
  - Pipeline and health: 3-column chip grid.
- **Tablet (761–1199px):** one desk column.
- **Mobile (≤760px):** one column, 12px side padding, 14px panel padding, 14px gaps.
  - Header stacks into compact rows.
  - Hero: Equity spans the full first row; Profit / loss and Days left share the second row.
  - Secondary KPIs stack vertically below 480px; two columns at 481–760px.
  - Price table header and each row use a CSS grid: Market, Price, 1h change, Trend. Source and age appear on a second line beneath each market's values.
  - Positions and trades become one card per row; each cell shows its column label from `data-label`, in a two-column grid.
  - Equity chart 200px high.
  - Pipeline chips: 2 columns.

## Visual style and inspiration
Cinematic midnight: deep navy and indigo shadows, soft teal and violet light, a few warm amber highlights. Resemble mist over dark water through diffuse radial gradients. Panels look like smoked glass, with cool moonlit edges and subtle colored glows. A very faint, static film-grain texture (opacity 3.5%) sits behind the content; dark vignette around the page edges. No reference images are published. The approved raven mascot assets in stream mode are the exception.

<!-- LOCAL INSPIRATION START -->
Inspiration reviewed locally (references kept only in this local copy):
- /workspace/bluecoat-stills/bluecoat-gdansk-s01.png — midnight navy (#02050d, #081021, #122841, #1f3e61), teal streetlights (#3f767b), red tail lights (#721c20).
- /workspace/porch-stills/porch-vilnius-s01.png — blue fog (#060e19, #0b1725, #18293d, #244264), warm windows.
- /workspace/leloskeelo/slow-tide/slow-tide-loop-still.png — rainy blue-gray night (#02060a, #182737, #314b5b), teal (#498c8a) and violet (#605d9c) reflections.
- /workspace/leloskeelo/lakefront-zero/Lakefront_Zero_Thumbnail.jpg and /workspace/leloskeelo/lakefront-zero/full_935.png — mint moonlight (#7ccfb7, #bff4dc), indigo (#40387f), amber lights (#7c6658), painterly texture and film grain.
<!-- LOCAL INSPIRATION END -->

The artwork is darker than a readable dashboard can be, so its highlight colors are brightened for text and data. Ink remains warm off-white. Headings use tight, moderately heavy sans-serif type with a quiet cinematic feel; numerical data and small labels use precise monospace.

## Color palette
| Token | Hex | Use |
|---|---|---|
| bg | #040812 | Page base |
| panel | rgba(12,22,40,.82) | Smoked-glass desk panels |
| panel2 | rgba(255,255,255,.035) | Inner cards |
| line | rgba(145,177,210,.18) | Borders and dividers |
| txt | #f1f0e8 | Primary text, warm ivory |
| mut | #acb9cb | Secondary text, mist blue-gray |
| grn | #6ce5b5 | Gains, live, healthy feed |
| red | #ff8190 | Losses, stale, feed gaps |
| amb | #f4c779 | Snapshot/desk-feed fallback |
| hl | #65d8d0 | Hyperliquid accent, teal |
| us | #bfa5ff | Alpaca/US accent, violet |
| paper | #ffd85c on #241c00 | PAPER ONLY badge |
| background glows | #12304b top left, #0d3d40 upper center, #302454 top right | Soft radial gradients |

## Spacing, radius, shadows
- Spacing scale: 4, 8, 12, 16, 20, 24, 32px.
- Desk padding 22px desktop, 14px mobile. Inner card gap 10px. Section heading margin 26px top, 10px bottom.
- Radius: desk panels 28px (slightly asymmetric, 28px 24px 28px 24px); hero cards 24px; inner cards 22px; table containers and chart frames 22px; table rows and price flashes 18px; empty states 22px; chips and badges full pill; progress bars full pill; chart tooltips 16px.
- Section headings are preceded by a short, curved, softly faded accent divider; no straight horizontal rules.
- Glass: backdrop blur 18px, 1px line border, soft inner top highlight.
- Shadow: `0 18px 48px rgba(0,0,0,.38), 0 2px 8px rgba(0,0,0,.22)`.
- Header is sticky at top with translucent dark background.

## Components and data

### Header
- PAPER ONLY badge, page title, live clock updating every second in Central Time (seconds included), last desk snapshot time and age, last live price update time, and the note that no real orders are placed and prices refresh every 8 seconds.

### Desk title
- Desk label, run name, trading style, start and end times, and a red HALTED label if halted.
- A small glowing accent mark distinguishes Hyperliquid (teal) from Alpaca/US (violet).

### Desk hero KPIs
- **Equity:** realized balance plus unrealized P/L from current prices; subtitle shows starting balance.
- **Profit / loss:** large percentage relative to start, with signed dollar amount below. Green if positive, red if negative, neutral if zero.
- **Days left:** whole days remaining until `runEndCt` (America/Chicago), rounded up. Shows "Ended" and 0 days after the run ends. Progress bar shows elapsed share of the run from `runStartMs` to the end. Subtitle shows end date.
- **Realized balance:** snapshot balance and live open unrealized P/L.
- **Desk feed:** calculated only from snapshot time minus last pull time. Under 3 minutes: green "OK at snapshot". Otherwise red "gap Xm at snapshot" (or "gap — at snapshot" if missing). Also shows last pull time and frozen % for this run and 24h. If every market on that desk has a fresh live browser price (or a newly fetched quote for a closed market), adds green "live prices OK". Snapshot age is independent and shown in the header.

### Live price table
- Market, price, 1h change, source, age, and a full-width area sparkline with gradient fill. Sparkline is green when the latest value is at or above the first, red otherwise.
- **Live:** green pill.
- **Live but stale quote:** red "stale" pill.
- **Closed market:** muted pill "live · mkt …".
- **Fallback:** desk snapshot price, amber "from desk feed"; red if that fallback is over 5 minutes old or missing.
- **Up / down flash:** the price cell flashes green or red, with a small ▲ or ▼, only when a newly fetched live price differs from the previous one. Flashes do not restart on unrelated re-renders.
- Row hover: faint white highlight.

### Positions
- Market, side, entry, stop, current mark, unrealized P/L in dollars and percent, opened time. Amber "desk" badge when the mark comes from the snapshot.
- Empty state: "No open positions." in a softly dashed container.

### Equity chart
- Realized equity over the current run plus a final live point, and a dashed starting-balance line.
- Smooth monotone curve (no overshoot), 2.5px line in the desk accent, vertical gradient fading to transparent.
- Thin horizontal gridlines only; refined tooltip showing the existing Central Time labels. Hyperliquid and Alpaca/US use their accent colors.

### Trades
- Closed time, market, side, entry, exit, net P/L. Profit green, loss red.
- Empty state: "No closed trades yet this run."

### Pipeline / health chips
- Ideas sent to GUARD, GUARD kills, JUDGE kills, BANKER blocks, paper fills, closed trades, wins/losses, feed frozen this run, feed frozen 24h. Each chip shows the value prominently above a muted label.

### Footer
- Existing legend and explanation of live versus snapshot data, Central Time, and paper-only disclaimer.

## Motion rules
- Price flash: 900ms ease-out from 28% green/red background to transparent, with no layout movement.
- Header live dot pulses gently every 2.4s.
- Chart draws in over 650ms on first load; later updates animate over 300ms only when data changes, otherwise no animation.
- Hover transitions 160ms.
- `prefers-reduced-motion: reduce` disables all animations and transitions, including charts; up/down arrows remain with a static colored background.

## Accessibility
- Text contrast at least 4.5:1 against dark surfaces. Primary and muted text exceed this.
- Direction and status are conveyed by text or arrows as well as color.
- Header uses semantic header/main/footer; desks are sections labeled by their headings.
- Sparklines are decorative (`aria-hidden`); equity charts have an `aria-label`.
- Clock does not announce every second to screen readers.
- Mobile tables retain their content without requiring sideways scrolling.

## Reference prices: Coinbase and Robinhood (added Dec 30, 2026)
Added before building, per the standing rule that the spec comes first. Owner request: "Can you drop in coinbase and Robinhood data as well?"

### Purpose and privacy
- Show outside reference prices next to each desk's price, so a frozen or wrong desk feed is visible at a glance.
- Market prices only. Nothing from any Coinbase or Robinhood account (balances, positions, orders, watchlists, account ids) is ever fetched for or shown on this public page.

### Sources
- **Coinbase (live in the browser):** public keyless ticker `https://api.exchange.coinbase.com/products/{BTC,ETH,SOL}-USD/ticker`, polled with the other live prices every 8 s. Price = last trade; quote time = ticker `time`.
- **Robinhood (from the snapshot):** equity quotes for NVDA, TSLA, AAPL, MU, SPY, GLD, fetched read-only by the refresh routine and carried in `snapshot.references`. Price = whichever of the regular-hours last trade and the extended/overnight last trade is newer; quote time = that trade's timestamp.
- Coinbase fallback: if the browser's Coinbase fetch fails, use Coinbase quotes stored in `snapshot.references` (if present) and label them "snapshot".

### Comparisons
- Difference = (desk price / reference price − 1) × 100, using the same desk price the Live prices table shows (live browser price, or desk-feed fallback).
- Coinbase: BTC, ETH, SOL on the Hyperliquid desk; BTC/USD, ETH/USD, SOL/USD on the Alpaca/US desk.
- Robinhood: NVDA, TSLA, AAPL, MU, SPY, GLD on the Alpaca/US desk; xyz:NVDA, xyz:TSLA, xyz:AAPL, xyz:MU on the Hyperliquid desk (same underlying share).
- xyz:SP500 vs SPY and xyz:GOLD vs GLD are different instruments on different scales (index level vs ETF share; gold ounce vs ETF share). Their cards show both prices and the reference quote age, but no percentage and a muted "different scale" note. No percentage is invented.

### Placement and layout
- New section **"Reference check · Coinbase & Robinhood"** inside each desk panel, directly below the Live prices table and above Open positions. The Live prices table keeps its six columns.
- Section heading uses the same style and curved accent divider as the other headings.
- Under the heading, one muted summary line: "N in line · N off by >0.5% · N not checked", plus "Coinbase live HH:MM:SS CT" (or "Coinbase from snapshot" / "Coinbase unavailable").
- Below that, a grid of rounded reference cards:
  - Desktop (two desk columns, each ~740px wide): 3 cards per row.
  - Tablet: 3 cards per row.
  - Mobile (≤760px): 2 cards per row; 1 card per row below 400px.
- Each card, top to bottom:
  1. Desk market name (semibold) on the left; source pill on the right: "Coinbase · live" (green), "Coinbase · snapshot" (amber), "Robinhood · snapshot" (amber).
  2. Reference price, large monospace, prefixed by a small muted label "ref".
  3. "Desk" price and the signed difference, e.g. "Desk 48,931.50 · +0.03%".
  4. Reference quote age, e.g. "quote 6s old", and for snapshot quotes the quote time in CT.
  5. Status pill (see states).

### Card style
- Background panel2 with a soft radial tint in the desk accent at the top right; 1px line border at low opacity; radius 22px 18px 22px 18px (asymmetric, no square corners). Padding 12px 14px. Gap 8px.
- Status pills are full pills, same badge style as the price table.
- No hard rules; cards are separated by gaps only.

### States
| State | When | Look |
|---|---|---|
| In line | abs(diff) ≤ 0.5% and reference quote fresh | green pill "in line", difference in normal text |
| Off | abs(diff) > 0.5% and reference quote fresh | red pill "off >0.5%", card border tinted red (rgba(255,129,144,.45)), soft red glow, difference in red |
| Older quote | reference quote older than 15 min (e.g. stocks after hours, or an old snapshot) | amber pill "older quote"; difference shown muted; never flagged red, because the two prices are from different times |
| Different scale | xyz:SP500 / xyz:GOLD | muted pill "different scale"; no percentage |
| No reference | Coinbase unavailable and no snapshot fallback, or Robinhood quote missing from snapshot | muted pill "no reference"; prices "—" |
| Desk price missing | desk has no price for the market | muted pill "no desk price" |

### Footer
- Add one sentence: "Reference check compares each desk's price with Coinbase (live in your browser, every 8 s) and Robinhood (from the desk snapshot, with its quote time). Differences over 0.5% are flagged unless the reference quote is older than 15 minutes."

### Unchanged
Palette, typography, organic-shape rule, price table, positions, equity chart, trades, pipeline chips, motion and accessibility rules all stay as specified above.


## Trading-desk panels (added Dec 30, 2026, before building)
Owner-approved additions, inspired by a multi-monitor trading-desk layout. All hard rules above still apply: artwork palette, no 90-degree angles anywhere, smooth curves, no hard rules, high contrast, no sideways scrolling on mobile. Public market data and paper numbers only; no account data, ids, ticket ids or paths.

### Page grid
- **Desktop (≥1200px):**
  1. Header (unchanged).
  2. **Market heatmap**: full-width glass panel.
  3. **Chart row**: Candlestick chart (about 2/3 width) beside Live order book (about 1/3 width), top-aligned, 20px gap.
  4. The two desk panels side by side (unchanged content, plus Reference check and Risk dial).
  5. **Pipeline feed**: full-width glass panel with two desk columns.
- **Tablet (761–1199px):** everything stacks in one column in the same order; chart row stacks chart then book.
- **Mobile (≤760px):** one column, same order; heatmap tiles 3 per row; pipeline feed stacks Hyperliquid then US.
- New full-width panels use the same smoked-glass style, asymmetric radius 28px 24px 28px 24px, and the desk-panel shadow. Section headings use the existing curved accent divider.

### 1. Market heatmap
- Heading "Market heatmap · 1h change". Subtitle: "Tile color = live 1h change, tile size = 1h USD volume. Tap a tile to open it in the chart."
- Two groups side by side on desktop (Hyperliquid left, Alpaca/US right), stacked on mobile, each with a small desk label and accent mark.
- 9 rounded tiles per group (radius 20px 16px 20px 16px). Tiles are laid out as a wrapping flex grid; tile flex-basis scales with the square root of 1h USD volume, clamped between 84px and 220px wide on desktop (mobile: 3 per row, size shown by a small volume label instead, so tiles stay readable).
- Each tile: market name (semibold), live price, signed 1h change, and compact 1h volume (e.g. "$178.7M").
- Color: green for gains, red for losses, intensity grows with |1h change| and saturates at 2%. Flat (0 or missing) = neutral panel2. Text stays ivory on all intensities (tint capped at 55% opacity).
- 1h change: same live value the price table uses (live price vs 1h reference), falling back to the snapshot 1h change.
- Volume: snapshot field `vol1hUsd` per market (desk feed's last pull). If missing, tile uses the minimum size.
- Selected tile: 2px accent ring (desk accent) with soft glow.
- Tiles are buttons (keyboard focusable).

### 2. Candlestick chart
- Heading "Candles · <desk> <market>". Controls on the right: market selector (rounded pill select listing all 18 markets grouped by desk), and a pill toggle group 5m / 15m / 1h (15m default). Selected toggle filled with desk accent at low opacity.
- Chart library: TradingView lightweight-charts v4 from jsDelivr CDN. Container rounded 22px, dark transparent background, no chart border; grid lines very faint and dashed-soft; crosshair labels rounded by the library.
- Candles: library default bodies, up #6ce5b5, down #ff8190, wicks same colors.
- Overlays: EMA20 (amber #f4c779, 1.5px) and EMA50 (violet #bfa5ff, 1.5px). Small legend chips under the controls.
- Volume histogram in a lower pane area (bottom 18%), green/red at 35% opacity.
- About 160 candles loaded; refresh every 30 s and on selection change.
- Sources: Hyperliquid desk markets from Hyperliquid `candleSnapshot` (xyz dex coins included). Alpaca/US crypto from Coinbase public candles (CORS `*`), falling back to Hyperliquid candles for the same coin. Alpaca/US stocks/ETFs from Hyperliquid xyz perp candles of the matching underlying, labeled "Hyperliquid xyz perp (proxy)" because the free stock sources do not send browser CORS; SPY and GLD use xyz:SP500 and xyz:GOLD and carry a "different scale" note.
- Paper markers from the snapshot:
  - Open position on that desk+market: horizontal price lines for entry (desk accent, dashed), stop (red, dashed), TP1/TP2/TP3 (green, dotted), each with a rounded label.
  - This run's fills, take-profits, stops and closes on that market: arrow/circle markers at the event time ("Entry L", "TP1", "Stop", "Exit").
- Time axis labels in Central Time.
- States: loading ("Loading candles…"), error ("Candles unavailable right now.").

### 3. Live order book
- Sits beside the candle chart and follows the chart's selected market.
- Heading "Order book · <market>". Source pill and, when both exist (crypto), a pill toggle Hyperliquid / Coinbase.
- Summary row of three rounded mini-cards: Best bid, Best ask, Spread (absolute and %), plus Mid.
- 12 ask levels (top, highest ask first) then a rounded mid/spread band, then 12 bid levels. Each row: price, size, cumulative size, with a rounded depth bar behind it (asks red tint growing from the right, bids green tint growing from the left), width proportional to cumulative size.
- Imbalance: "Buy/sell imbalance" with a rounded pill bar split green (bid share) / red (ask share) over the shown levels, and signed % (bid − ask) / (bid + ask).
- Poll every 4 s, only for the selected market, only while the tab is visible (Page Visibility API); refresh immediately when the tab becomes visible again.
- Sources: Hyperliquid `l2Book` for all Hyperliquid markets and as proxy for US stocks; Coinbase `/products/<pair>/book?level=2` for crypto.
- US desk stocks/ETFs: show the matching Hyperliquid xyz perp book labeled "Hyperliquid xyz perp · proxy" (SPY→xyz:SP500, GLD→xyz:GOLD with "different scale"). If that fails, rounded empty state "No public order book for this market."
- Footer note in panel: "Public market depth, refreshed every 4 s while this tab is visible."

### 4. Risk dial (inside each desk)
- Placement: inside each desk panel, directly under the secondary KPI row (realized balance / desk feed) and above Live prices.
- Layout: rounded inner card (22px), dial on the left (about 120px), figures on the right.
- Dial: circular gauge drawn as SVG arc with rounded caps, 270° sweep starting bottom-left, track in line color, value arc green below 50% of limit, amber 50–80%, red above 80%. Center text: percentage used of the limit.
- **Hyperliquid desk:** drawdown from peak equity this run vs a 8% reference; open risk in $ (sum of open positions' risk at stop) vs 1% of equity per trade, shown as "$x open risk · limit $y per trade (1%)"; halted flag if present.
- **Alpaca/US desk (Run 3):** drawdown from peak equity vs the 8% halt; daily loss vs start-of-day equity against the 3% daily limit; PDT day trades used x/3 (rolling 5 business days); halted flag.
- Snapshot fields added per desk under `risk`: peakEquity, drawdownPct, startOfDayEquity, dailyPnlPct, dayTradesUsed, dayTradeLimit, openRiskUsd, riskPerTradeUsd, halted. No ids.

### 5. Pipeline feed
- Full-width panel below the desks. Heading "Pipeline feed · latest events this run".
- Two columns on desktop (Hyperliquid, Alpaca/US), stacked on mobile. Up to 25 events per desk, newest first, current run only.
- Events: idea to GUARD, GUARD pass/kill, JUDGE pass/kill, BANKER ticket, BANKER block, paper fill, TP1–TP3, stop-out, close.
- Each event is a rounded card (18px 16px 18px 16px) with a round icon bubble (accent-tinted by type), event label, market and side, time CT, and one-line reason (clamped to 2 lines).
- Icon colors: idea teal, pass green, kill red, BANKER violet, fill amber, TP green, stop red.
- Reasons: GUARD details (E, p), JUDGE one-line verdict from the ledger, BANKER notes; ticket ids removed from all text.
- Empty state: "No pipeline events yet this run."
- Snapshot field per desk: `events` list of {ms, t, type, market, side, reason}.

### Reference check
As specified in "Reference prices: Coinbase and Robinhood" above.

## Freshness (added Dec 30, 2026, before building)
Purpose: make old desk snapshots, old desk feeds and paused browser prices obvious without interrupting the visitor. These indicators are display-only and never affect trading or paper state.

### Data and privacy
- The snapshot builder writes `generatedAt` as a UTC ISO-8601 timestamp, retaining the existing `generatedMs` and `generatedCt`. The page uses `generatedAt`, falling back to `generatedMs` for older snapshots.
- Each desk keeps `feed.lastPullMs` (Unix milliseconds) and `feed.lastPullCt`: the newest price pull recorded for that desk in the snapshot.
- Optional top-level `lastHeartbeatCt` contains only the CT timestamp from the last line of the heartbeat log, normalized to `YYYY-MM-DD HH:MM:SS CT`. If the log is missing, empty or unreadable, or its last line has no valid timestamp, the field is omitted. No other log text is published. All fields pass the existing privacy check; no paths, ids or account data are added.

### Thresholds and behavior
| Condition | Presentation |
|---|---|
| Snapshot age ≤ 75 min | No snapshot banner. |
| Snapshot age > 75 min and ≤ 3 h | Amber banner: "Desk data is X old — heartbeat should refresh it within the hour". |
| Snapshot age > 3 h | Red banner: "Desk data is stale (X old)". |
| Snapshot time missing or invalid | Amber banner: "Desk data time is unavailable". |
| Desk's newest pull > 10 min older than the snapshot time, or no pull recorded | That desk's feed status becomes a red full-pill badge "feed stale at snapshot". |
| A desk's live browser price source fails for > 60 s | Amber full-pill "live prices paused" in the header. |

- Snapshot age = current browser time minus snapshot generation time. X is a readable duration such as "76 min", "3 h 5 min" or "2 d 4 h". Negative ages from small clock differences count as zero.
- Desk feed health is measured only against the snapshot time, so an old snapshot does not by itself mark a previously healthy desk feed stale. Existing desk statuses remain for pulls at most 10 minutes old: green "OK at snapshot" under 3 minutes, red "gap Xm at snapshot" from 3 through 10 minutes. Live browser prices remaining OK do not hide a stale desk badge.
- Live browser prices are tracked separately for Hyperliquid crypto, Hyperliquid stock and gold perps, Alpaca crypto and CNBC stock quotes. A source is failing when its request errors or returns no usable price. The failure clock starts at that source's last successful fetch, or at page load if it never succeeded. The pill names the affected sources in its tooltip and accessible label, and disappears automatically when all tracked sources recover.
- A closed stock market that still returns a successful quote response is not a live-price failure. Coinbase reference prices, candles and order books keep their own existing status indicators.
- Freshness is evaluated when the snapshot loads and after price polls, every 30 seconds on a dedicated timer, and when the tab becomes visible again. A fresh snapshot clears the banner automatically.

### Layout, visual style and typography
- The banner sits directly below the sticky header and above the desks, aligned with the content width (max 1600px). It scrolls with the page so the sticky header stays compact. If the snapshot banner is hidden, no empty space remains.
- Banner: deep navy base #040812 with a soft radial wash of amber #f4c779 or red #ff8190, a muted tinted border and a subtle glow. Asymmetric rounded corners 26px 22px 26px 22px; 14px 20px padding. No square corners, straight divider lines or hard edges.
- Warning text: Inter 14px, semibold, in the warning color, with natural wrapping. A second line in muted #acb9cb, Inter 12px, says that the warning refers to desk balances, positions and history and that browser prices are checked separately. The main sentence stays exact.
- A small rounded, decorative dot precedes the text. Text carries the meaning, so color is never the only signal.
- The amber live pill sits directly after "Live prices" in the header metadata. Amber #f4c779 text on a pale amber tint, Inter 11px semibold, 2px 10px padding, full pill radius. Desk stale badges use the same pill shape with red #ff8190.
- "Last heartbeat: <CT time>" appears in the header after the last desk snapshot only when the snapshot contains that field. It uses the existing muted #acb9cb header text and warm ivory #f1f0e8 values. Timestamps use the existing Central Time display.
- Both notices use polite live regions and update their text only when it changes. No flashing or pulsing animations.

### Desktop and mobile
- Desktop (1400px): banner spans the content width, with the warning and supporting line stacked.
- Mobile (390px): banner has 12px side margins, 12px 16px padding, 22px 18px 22px 18px corners and 13px main text. Header metadata and pills wrap onto additional rows. Desk badges may wrap their text while keeping rounded corners. No horizontal scrolling.

## Your trades (added Dec 30, 2026, before building)
This section supersedes earlier placement notes. The owner usually views the dashboard on a phone, so this is phone-first. "Your trades" is the first panel directly under the header: (1) combined total equity hero, with each desk's status beneath it; (2) active trades. With the normal snapshot (four open positions), the summary and active trades must be visible without scrolling on a 390×844 phone and a 1400×1000 desktop. The existing stale-data banner, when present, moves directly below this panel so it remains visible as a warning without displacing trade status. It is still the same banner with the same thresholds.

### Order of the whole page
Trading dashboards put current money and open exposure first, then risk, then broad market context, then detail for a chosen market, and finally history and reference data. This follows common brokerage and trading-terminal hierarchy.
1. **Total equity and desk status** — answers immediately how much the paper fund has and how each desk is doing.
2. **Active trades** — shows live profit/loss and how close each trade is to its stop or target; today's closed trades follow them.
3. **Risk dials** — shows how close each desk is to its drawdown and trading limits before looking for new opportunities.
4. **Market heatmap** — shows what's hot and where all watched markets are moving over the last hour.
5. **Candlestick chart and order book** — gives detail and buying/selling depth for the market selected above.
6. **Pipeline feed** — explains recent ideas, approvals and kills, which may lead to the next trade.
7. **Equity curves** — shows performance history over the current run, with recent closed-trade history alongside.
8. **Price tables and Coinbase/Robinhood reference checks** — detailed quotes, sources and cross-checks for verification; remaining desk details and pipeline counts follow here.
9. **Footer** — explains data sources, colors, timing and the paper-only notice.

Every section gets one short muted subtitle explaining why it matters. Risk dials, equity curves and price tables move out of the lower desk panels into their own full-width sections; no data or control is removed or duplicated. Each of these new sections shows the desks side by side on desktop (≥1200px) and stacked on tablet and phone, preserving element ids. The lower desk-details panels keep their existing run information, open-position table and pipeline counts, placed after the price tables.

### Visual style and typography
- Use the artwork palette: background #040812, text #f1f0e8, muted #acb9cb, green #6ce5b5, red #ff8190, amber #f4c779, Hyperliquid teal #65d8d0, Alpaca/US violet #bfa5ff. A future desk uses amber.
- Smoked-glass outer panel, asymmetric corners 28px 24px 28px 24px. Inner cards 22px 18px 22px 18px; pills and progress bars fully rounded. No square corners or hard divider lines. Soft radial washes, no flashing.
- Inter for labels and headings; JetBrains Mono with tabular numbers for money and prices. Text contrast at least 4.5:1. Signs and words accompany color.

### Total and desk summaries
- Intro label "Your trades" with a small price-status pill (live prices, or snapshot/fallback when any open position lacks a fresh live price). Subtitle: "Where your paper money stands right now".
- **Combined hero:** sum of every desk in snapshot `desks` (currently Hyperliquid $100 and Alpaca/US $1,000, combined start $1,100). Big total equity, signed dollar change and percentage change versus the summed starting balances. Percentage = total change / total start. Also show combined starting balance.
- **Desk cards beneath:** generated from snapshot `desks` in order, so an additional desk appears automatically. Each has a desk-colored organic dot and name, equity, starting balance, signed dollar and percent change, open-trades count, total open P&L, today's realized P&L, total open risk in dollars, and feed status. Halted desks show a red HALTED label.
- Equity = the desk's realized balance plus live open P&L, matching the existing desk panels; fallback to snapshot equity if balance is missing. Equity and P&L update with the existing 8-second browser price feed.
- Today's realized P&L is the sum of that desk's `trades` closed on the current calendar day in America/Chicago. It is labeled "Today closed" on desktop; fees and partial exits on still-open trades are reflected in equity. The snapshot builder adds a per-desk daily closed-trade total computed from all closed trades, so the existing 40-trade public history limit cannot undercount it. If that field is absent or from another day, fall back to the trade list.
- Open risk uses the existing desk risk figure (remaining risk), falling back to the sum of position `riskUsd`.
- Feed status reuses the existing snapshot feed assessment: green "Feed OK at snapshot", red gap or stale warning.

### Active trade cards
- One rounded button per open position, in desk order. Desk accent appears as a soft corner glow, a small organic dot and the desk name (abbreviated HL or US on phones). Headline: market and a LONG/SHORT pill on the left; live P&L in dollars and R on the right.
- Price: use the same desk+market from the existing live browser feed, refreshed every 8 seconds. If unavailable, stale or older than the existing live limit, use that position's snapshot `mark` and label the price "Snapshot". A closed stock market's last quote may still be used, labeled "Last". Never substitute another venue's proxy price into P&L.
- P&L = (price − entry) × remaining quantity × (+1 long / −1 short). R = directional price move / absolute distance from entry to the fixed stop. Green for profit, red for loss, ivory for zero.
- Four price fields: Entry, Live (or Snapshot/Last), Stop, Next TP. Next TP is the first remaining unfilled target in `tps`.
- A small rounded progress bar runs from Stop (left) to the final remaining target (right), for both longs and shorts. Tick marks show entry and the next target. A round marker shows the current price, clamped to the ends. Below it, label Stop, entry and final target on desktop; phone uses a compact bar.
- Footer: distance to stop as a percentage of current price, and time open from `openedMs` (fallback `openedCt`). Amber warning, taking precedence over green/red, when the remaining distance to stop is 25% or less of the original entry-to-stop distance, including prices already beyond the stop. Show the words "Near stop" as well.
- One truncated line under each card: **Why this trade:** signal score S, GUARD expected value E and JUDGE's PASS reason, taken from that desk's ledger for the same market at or before the position opened, within the current run. The builder adds optional sanitized `why`, limited to 220 characters. Omit the line if no matching ledger information exists. Full published text is available as a tooltip and to assistive technology.
- Click, tap, Enter or Space on a card selects that position's desk and market in both the existing candlestick chart and order book, and scrolls to the chart. Periodic updates preserve keyboard focus.

### Closed trades and empty states
- Each desk without open positions shows a compact rounded empty state naming the desk: "No open trades — watching N markets", where N is the length of that desk's market list.
- Below open positions: "Closed today" and compact chips, newest first, with a desk-colored dot, market, side, WIN/LOSS and signed dollars. If none, show "No closed trades today." Chips wrap; if there are more than 12, show the latest 12 and a note that the rest are in the lower history.
- Loading state: "Loading your trades…". If the initial snapshot fails, show a short unavailable message.

### Desktop and tablet
- Desktop (1400px): outer padding 14px 20px. The combined hero spans the width as one horizontal band with a 44px equity number. Desk cards sit directly beneath it in equal columns, with 28px equity numbers. Active trades form a grid of up to four equal cards per row (fewer cards share the row, minimum two columns); more than four wrap onto another row. Empty states sit in a compact row.
- Tablet (761–1199px): total hero on top, desks two per row, active trades two per row.
- The complete desktop panel should fit within the top 1100px.

### Mobile (≤760px)
- The sticky header becomes more compact without removing live status: tighter padding, smaller clock, and the redundant "No real orders…" note is hidden on phones because the PAPER ONLY badge and footer already say this. All timestamps, heartbeat and paused-price warnings remain.
- Outer panel: 10px padding, 24px 20px 24px 20px corners. The summary always stays at the top. Combined hero: 40px equity number with the change and starting balance beside it.
- Desk cards: two columns beneath the hero, 25–27px equity numbers; with an odd number of desks the last card spans the row. Everything wraps naturally; no page-wide horizontal scrolling.
- Active trade cards stack vertically beneath the summaries, full width, with reduced padding and line heights. All fields and the one-line reason remain visible. Empty states and closed-trade chips follow. No horizontal carousel is needed.

### Privacy
- Paper only and read-only. New builder fields are limited to the sanitized trade explanation and aggregate daily closed P&L. No ids, paths or account data. The existing privacy check remains in force.


## Stream mode (TikTok LIVE) (added Dec 30, 2026, before building)
Owner request: show the paper fund on TikTok LIVE. Viewers cannot tap or scroll, so `live.html` is a separate, self-running vertical page. All hard rules above still apply: artwork palette, no 90-degree angles anywhere, organic rounded shapes, smooth motion, high contrast, paper only, no account data, ids, addresses or keys. `index.html` stays the operator dashboard and gains only a subtle footer link to stream mode.

### Canvas and scaling
- Design canvas 1080 x 1920 (9:16). The page scales the canvas uniformly to fit any window (`scale = min(vw/1080, vh/1920)`) and centers it; unused space is letterboxed in the page background #040812. No scrolling, no interaction required.
- On a 390 x 844 phone the canvas is 390 x 693, centered, with letterbox bands above and below.

### TikTok safe zones (1080 x 1920 coordinates)
- Top 10% (y 0-192): TikTok LIVE header. Background only.
- Right 15% (x 918-1080): action buttons (like, comment, share). Background only.
- Bottom 30% (y 1344-1920): comments, gifts, caption. Background only.
- Left margin 48. Key content lives in x 48-900 (852 wide), y 204-1332: the upper-middle band.
- `?guides=1` draws a hidden overlay: translucent red bands over the three unsafe zones with labels, and a dashed rounded outline of the safe area. Off by default.

### Always-on layers (never cycle away)
1. **Header strip** (y 204-276): left, the pill "PAPER TRADING · NOT FINANCIAL ADVICE · NO REAL MONEY" (#ffd85c on #241c00, fully rounded). Right, the wordmark "LeloSkeelo" with "@leloskeelo8" beneath in muted text. Beside it a pulsing live dot (green when live prices arrived in the last 60 s, amber otherwise) and the CT clock (h:mm:ss AM/PM CT) in JetBrains Mono.
2. **Hero** (y 292-548): label "TOTAL EQUITY · BOTH PAPER DESKS". Combined equity, huge (about 150px, weight 800, tabular numerals), animated count-up/down over 0.9 s when it changes. Under it a rounded pill with the signed $ and % change vs the combined start ($1,100, or the sum of desk starts), green up / red down, plus "started at $1,100". Small amber pill "data catching up" appears here only when the snapshot is more than 75 minutes old (never red on stream).
3. **Scene area** (y 566-1216): the cycling scenes, with a small scene title and six rounded progress dots at its top.
4. **Ticker** (y 1236-1332): the bottom of the safe area. A rounded glass capsule with softly faded ends, scrolling live prices for all 18 markets (Hyperliquid desk markets then Alpaca/US markets), each item "desk dot · market · price · 1h change", green/red by 1h change. Loops seamlessly; static under reduced motion.

### Scenes (about 12 s each, `?speed=seconds` changes it)
Smooth crossfade with a gentle 28px upward slide (0.8 s). Order:
1. **Desks** — two large glass cards, Hyperliquid $100 desk (teal) and Alpaca/US $1,000 desk (violet): desk name, run name, live equity (about 84px), signed $ and % vs start, a rounded progress bar of equity against start, open trade count, and run-to-date wins/losses. Halted desks show an amber "HALTED" pill.
2. **Open trades** — up to four big cards. Each: market (friendly name, e.g. NVDA, S&P 500, Gold), LONG/SHORT pill, desk dot, live P&L $ and R, entry / now / stop / first target, and a rounded stop-to-target progress bar (stop at the left in red, final target at the right in green, entry tick, glowing marker at the current price). Plain-English one-liner: "Betting NVDA falls — stop at 138.32, first target 135.85" ("rises" for longs). Empty state: "Bots are watching 18 markets — no trades open".
3. **What's moving** — top 5 movers by absolute 1h change from live prices, across both desks (a market listed on both desks appears once, preferring the Hyperliquid listing). Each row: rank bubble, market, desk label, price, big signed 1h change, and a rounded bar whose length is proportional to |1h change|.
4. **How it works** — the bot pipeline as an animated vertical flow with a glowing pulse travelling down it: Scouts find (HUNTER crypto · ORACLE stocks · MINER gold) → GUARD checks the math → JUDGE debates bull vs bear → BANKER sizes the trade → SNIPER places the paper trade → SCRIBE logs everything. Each step has a plain one-liner. Footer line: "Nobody skips a step. Paper trades only."
5. **Scoreboard** — today's closed trades (market, side, result, P&L) and run-to-date totals per desk and combined: closed trades, wins, losses, win rate, realized P&L. Empty state: "No trades closed yet today."
6. **Chart** — big smooth line (monotone curve, gradient fill) of the market with the largest open position by dollar size; if nothing is open, the top mover. 5-minute candles from Hyperliquid (US stocks use the matching Hyperliquid xyz perp). Horizontal rounded-label lines for entry (desk accent), stop (red) and targets (green). Title shows market, side and live price. If no position is open the chart shows price only.

### Event alerts
- Detected by diffing snapshots (every 60 s): a position that was not in the previous snapshot = "NEW TRADE: SHORT SOL"; a trade newly in the closed list = result banner. Also detected live: price crossing a stop or a take-profit level of an open position = "STOPPED OUT −$1.12" / "TARGET HIT +$0.42". The first snapshot never triggers alerts, and a live crossing is announced once per position and level.
- Banner: large rounded glass capsule over the scene area, about 6 s, springy scale-in and fade-out, colored by outcome (teal for new trade, green for profit, red for loss). Scene cycling pauses while a banner shows, then resumes. Queued if several arrive together.
- Optional soft chime, off by default; `?sound=1` enables it (browsers may keep it silent until the page is clicked once).

### Raven mascot (preview, Dec 30, 2026; written before building)

Status: local preview only, awaiting the owner's approval of screenshots. This subsection applies only when the raven is shown.

**Placement and size**
- A transparent 220 x 220 px LeloSkeelo raven sits on the right-hand side of the equity hero: x 680-900, y 310-530. A soft, circular teal-to-violet glow sits behind it, inside the same box. No frame, no background box, no pointer interaction; the mascot is decorative (`aria-hidden`).
- The hero narrows to x 48-668 (620 px wide), leaving a 12 px gap. Its text stays fully inside the hero: padding 18px 30px, label 22px, equity up to 110px (reduced automatically if a wider value appears), and the change, starting balance and amber data-catching-up pill fit within the card. Equity remains the largest number on the page.
- Why here: the hero row is already 256 px tall, so the raven fits without shortening anything. All six scenes keep their full height and width, especially the four open-trade cards. A 220 px slot above the ticker would take more than a third of the scene height. The raven stays in one place across every scene, and the equity is still the first thing read from the left.
- `?raven=0` hides the raven and restores the original full-width hero and its original typography. It does not load mascot images or videos.

**Safe zones and layering**
- The entire 220 x 220 box, including wings, glow and sparkles, is clipped to that box. It lies inside the key content area x 48-900, y 204-1332: below the top 10% (y 192), left of the right 15% (x 918), and above the bottom 30% (y 1344).
- It does not overlap the header, hero, scenes, alert banner or ticker. Alert banners remain over the scene area. Guides stay above the raven so `?guides=1` can verify it.
- Desktop / LIVE Studio (1080 x 1920): 220 x 220 px. At 540 x 960 it is 110 x 110 px. On a 390 x 844 phone the whole canvas scales uniformly, so the raven is about 79 x 79 CSS px and keeps the same relative position.

**States**
- Default: transparent WebM `idle`, looping.
- Each alert, at the moment its banner appears: new paper trade plays `trade_open` (1.8 s); target hit plays `target_hit` (2.0 s); stopped out plays `stop_out` (1.8 s). Each plays once. Queued alerts trigger their reaction only when their own banner starts.
- Other closures: closed in profit uses `target_hit`; a generic position close with no known result plays no reaction and keeps its original soft chime.
- `thinking` loops throughout the "How it works" scene. A reaction interrupts thinking, and after any reaction the raven returns to thinking if "How it works" is showing, otherwise idle.
- Double-buffer the videos so switching does not flash an empty frame. Pause inactive videos.

**Sound**
- Silent by default. With `?sound=1`, each alert plays its matching MP3 once (`open`, `target_hit`, `stop_out`) instead of the previous synthesized chime, so the two do not overlap. A generic neutral close keeps the previous soft chime. Videos themselves are always muted.
- With `?raven=0&sound=1`, alert sounds still play, since the mascot and sound are independent.
- `?music=midnight` or `?music=highway` loops the selected background track independently of `?sound=1`, at volume 0.35 (the tracks are already mixed low), and ducks to 0.18 during an event sound. No music is downloaded unless requested. Unknown values are ignored.
- If the browser blocks autoplay, keep the page visual and retry on the first click, tap or key press; do not show pop-up controls on stream and do not play a stale alert later. Audio errors never block alerts.
- LIVE Studio / OBS: open the page in the browser-source or web source and enable that source's option to capture or control audio (in LIVE Studio, check the source properties and the audio mixer; in OBS, "Control audio via OBS"). If audio is still blocked, click the page once in an interactive view. Test with a private preview before going live.

**Fallbacks**
- Use compressed VP9 alpha WebM in Chrome, Edge and Firefox. Detect Safari and all iOS/iPadOS browsers first and use transparent PNG frames there, because Safari does not reliably preserve WebM alpha.
- Check the decoded WebM's corner pixel for transparency. If WebM fails, cannot play, or is opaque, switch to the PNG sequence drawn on a transparent canvas.
- PNG fallback: 220 x 220, 15 fps palette PNG frames, packed into one sprite sheet per animation (five sheets total, to make publishing easier), loaded only on browsers that need them. If a reaction cannot load, use the static idle frame; if that also fails, hide the raven. Never ship or display the opaque MP4.
- `prefers-reduced-motion`: show a static transparent idle PNG only, with no animation in any scene or alert, and no extra CSS motion. Respond to changes in this preference while the page is open. Opt-in audio still works.
- Assets live in `assets/raven/` and are served from the same origin. WAV and MP4 originals are not published.

**Small fixes to existing layout issues**
- The header's paper-trading disclaimer previously overlapped the top of the hero. When the raven is shown, put the LeloSkeelo wordmark and handle on one row and reduce the disclaimer pill's vertical padding so both header rows fit above the hero.
- In mobile browser emulation, the unscaled 1080 px canvas expanded the mobile layout viewport and zoomed into the page. Fix the stage to the viewport (`position:fixed`) in both raven and hidden-raven modes, so the whole canvas fits a phone.
- With the raven shown, the amber data-catching-up pill moves to the top right of the hero, beside the equity label.

**Demo and query parameters**
- `?demo=alerts` queues three locally simulated alerts after the first load: new trade, target hit, stopped out. Each banner is labeled DEMO and uses the normal alert queue, reactions and opt-in sounds. Runs once per page load and never changes data or trading state. Combine with `?scene=4` to test a reaction during thinking.
- Query parameters add: `?raven=0`, `?music=midnight`, `?music=highway`, `?demo=alerts`.

### Norse theme (preview, Dec 30, 2026; written before building)

Status: local preview only, awaiting the owner's approval. Starts from the raven preview and keeps its header-overlap and mobile-zoom fixes. The "Raven mascot" subsection still applies except where this one changes it.

**Owner rules for this theme**
- No runes or symbols anywhere. Raven/crow heads are allowed. Every texture is inspected visually before use; any texture with runes or symbols is skipped or cropped, and reported.
- Numbers stay clearly readable. Panels get a dark, mostly opaque backing so the tree and stone never show through the numbers.
- TikTok safe zones still apply to key numbers and text. Decorative tree, nest and frame may extend into the unsafe zones but must not hide content.
- No 90-degree angles in UI elements.

**Layer order, back to front**
1. `textures/bg_texture.png` (stone and ash-wood), full canvas, replacing the gradient background.
2. Tree: `tree/tree_sway.webm` (transparent, looping). `tree/tree_bg.png` underneath as the still fallback, and alone under reduced motion or if the video fails.
3. Crow, perched in the nest.
4. `tree/nest_front.png`, the front rim of the nest, over the crow's legs.
5. Panels, banners and text (the existing header, hero, scenes, ticker and alerts, restyled).
6. `textures/frame_border.png`, with its two raven-head corners.
7. `textures/glow_veins.webm` on top, optional, at low opacity (about 0.45) so it never sits over numbers at full strength. Hidden under reduced motion or if it fails. Never use the MP4 versions, which have an opaque background.

**Crow in the nest**
- Moved perch (approved for the local preview): the tree, including its animation and still fallback, both parts of the nest, and the crow are shifted 100 px left and 10 px down from the asset README positions. Nest center is (746, 402). Crow remains scaled 0.62 (317 x 317 px), top-left (574, 157). The background texture, frame and frame glow stay in place.
- A small static strip behind the tree continues the original trunk to the right edge, so moving the tree does not leave a straight cut in the trunk.
- On desktop and phone the whole canvas scales together, so these canvas coordinates stay the same. Every crow state, including target-hit wings and sparkles, must remain between y 192 and y 1344 and left of x 918.
- The equity card spans x 48–585 (537 px wide), with slightly reduced side padding to preserve the equity font size. Its value, change, starting balance and data-catching-up notice must remain inside the rounded card. The card must not cover the crow or the nest. `?raven=0` keeps its existing behavior of restoring the full-width equity card.
- The idle loop wanders across its canvas, so it is not used while perched. Between reactions the crow shows static idle frame 0. Reactions (`trade_open`, `target_hit`, `stop_out`) play once on their alert and return to the still. `thinking` loops during "How it works"; it stays in place.
- Under reduced motion the crow is always the static idle frame.
- `?raven=0` hides the crow; the nest and tree stay.
- Verify the moved perch with `?guides=1` at 1080 x 1920 and 390 x 844.

**Restyle**
- Hero, desk cards, trade cards, mover rows, pipeline steps, scoreboard tiles, closed-trade rows, chart box and ticker use `panel_card.png` as a stretched background (rounded corners preserved) over a dark fill of about 92% opacity.
- Alert banner uses `banner_plate.png` the same way, with the outcome color as a soft outer glow.
- `divider.png` may be used as a decorative separator only where it does not cross text.
- Text colors unchanged; muted text stays readable on the dark panel fill.


**Built notes (Dec 30, 2026, local preview)**
- All supplied textures were inspected. None contain runes or symbols. The knotwork bands are interlaced braid patterns, and the frame corners are the approved raven heads. No texture was skipped. `divider.png` is included but not placed, because there is no gap between sections where it would not crowd text.
- Between reactions the crow is static idle frame 0. `thinking` loops on How it works. The wandering idle loop is not shipped.
- Panels use `panel_card.png` over a near-opaque dark fill (#050a14). The alert uses `banner_plate.png` the same way.
- Glow veins are drawn at 42% opacity with screen blending.
- The original perch put the crow's beak and target-hit wings into TikTok's unsafe zones. The moved perch above replaces it.
- Moved-perch measurements across all WebM and PNG fallback frames, including sparkles (alpha ≥ 16/255). Safe area: top y 192, right x 918, bottom y 1344. Equity card right edge: x 585.

| State | x range | y range | Clearance to top | Clearance to right | Clearance to bottom | Clearance to equity card |
|---|---|---|---|---|---|---|
| idle | 656.6–834.0 | 266.0–436.9 | 74.0 | 84.0 | 907.1 | 71.6 |
| trade_open | 655.0–844.0 | 262.0–437.0 | 70.0 | 74.0 | 907.0 | 70.0 |
| target_hit | 588.0–883.0 | 194.0–468.2 | 2.0 | 35.0 | 875.8 | 3.0 |
| stop_out | 648.0–835.0 | 258.0–436.9 | 66.0 | 83.0 | 907.1 | 63.0 |
| thinking | 654.0–837.0 | 263.0–437.0 | 71.0 | 81.0 | 907.0 | 69.0 |

- Current equity (about $1,103) renders at 98 px on the 1080 px canvas, previously 110 px; about 35.4 px on a 390 px-wide phone. Side padding is 24 px. It remains larger than the 84 px desk values.
- During target hit, a few small sparkles reach the area behind the clock and the disclaimer pill; the crow's head stays below the clock.

**Kept behaviors**
Reactions and sounds on alerts, thinking on How it works, `?sound=1`, `?music=`, `?raven=0`, `?demo=alerts`, reduced motion, and the Safari PNG fallback, now using the new crow frames.

#### Crow visibility at phone size (Dec 30, 2026)

- Separate the dark perched crow from the dark tree with a static, soft teal and violet moon halo behind the nest. The halo sits above the tree layer and below the crow; it fades to transparent without hard edges, and fades out before the equity card. Hide it when the crow is disabled or hidden.
- Apply the same gentle brightness and contrast lift and teal/violet rim-light drop shadows to the static idle image, WebM videos, PNG fallback canvas, and reduced-motion still. Cover idle, trade_open, target_hit, stop_out, and thinking. Keep the crow dark and preserve the front of the nest above its feet.
- Keep the existing 317 px crow and its position at (574, 157). The target-hit wings already reach y 194 and x 588, only a few pixels from the top safe boundary (192) and the equity card (585), so enlarging the crow by 10–15% would cross those limits.
- All lighting is static, including with reduced motion. No symbols or hard-edged shapes.

#### Phone readability, timing and low trade alerts (Dec 30, 2026)

This subsection takes precedence over earlier conflicting stream-page details.

**Timing**
- Open trades and Chart: 25 seconds each. How it works: 8 seconds. Desks, What's moving and Scoreboard: 12 seconds. A valid `?speed=seconds` overrides every scene; `?scene=N` still pins a scene.

**Layout**
- Move the yellow paper-trading disclaimer out of the header to a standalone pill directly below the equity card, at y 522, with 28 px text. The header becomes one row (y 198–250). Move the equity card up from y 292 to y 256, keeping x 48–585 with the crow and its current size. Scenes begin at y 578.
- Ticker text grows from 28 to 42 px. When the sound button is visible, give the ticker more width (x 48–570) and stack each complete item on two lines; the sound button sits to its right (x 584–900), with wrapped text.
- All key content remains within x 40–918 and y 192–1344.

**Readability**
- LONG/SHORT pills grow from 22 to 36 px. Ticker 28 → 42 px. Trade P&L 36 → 54 px; closed-trade P&L 31 → 46.5 px; desk P&L 34 → 51 px; equity-card P&L 26 → 39 px; scoreboard and run P&L increase proportionally.
- Open trades show the two positions with the largest absolute live P&L when more than two exist, plus "+N more open". Show stop, entry, current price and target in a readable grid at 36 px or more. Shorten the explanation to "Betting X falls/rises" at 36 px, removing repeated stop and target values. Remove secondary R-multiple text.
- How it works shows six single-line steps at 40 px: SCOUTS — find trade ideas; GUARD — checks the math; JUDGE — debates bull vs bear; BANKER — sizes the trade; SNIPER — opens paper trades; SCRIBE — logs everything.
- Chart labels for entry, stop and target are 36 px. Label only entry, stop and the first target, separating labels vertically if the lines are close.
- Cut the repeated starting-equity line from the equity card; each desk still shows its starting amount.
- Cut small secondary subtitles and enlarge remaining scoreboard text. Show the two most recent closed trades. Scoreboard closed rows use two lines; show up to two recent closed rows if needed to fit, retaining the "+N more today" chip.

**Trade alerts**
- Real position openings and closings detected between snapshots, and live stop/target crossings, show an alert and trigger the existing crow reaction. Opening uses `open`; profitable closes and targets use `target_hit`; losing closes and stops use `stop_out`. Audio remains subject to `?sound=1` and the browser unlock. The initial snapshot does not announce old trades.
- Avoid duplicate alerts when a live crossing is followed by the corresponding closed trade in a snapshot.
- The alert is a rounded, low strip at x 48–900, directly above the ticker (and above the sound-button row when that is visible), fully above y 1344. It never covers the equity card.
- Background midnight blue #0b1430, teal #65d8d0 and violet #bfa5ff border and text. Only P&L values use green or red. Main alert text is about 42 px.
- While an alert is visible, shorten the scene area above it and fit the active scene into that space, restoring the scene when the alert ends. The ticker and sound button remain visible and usable. Temporarily hide the scene heading and reduce padding and gaps so the main text keeps its full size.

#### Scene containment and price ticker (Dec 30, 2026)

This subsection supersedes earlier layout details where they conflict.

- Every scene uses normal flex/grid flow. Its content must stay inside the scene, below the scene heading and above the ticker. Cards and rows do not shrink below their content and spill into neighboring cards.
- **Scoreboard:** show the three most recent trades closed today. If there are more, put a rounded **+N more today** chip beside the "Closed today" heading; totals still count every trade. Each closed row stays on one line, with long market names ending in an ellipsis. The per-desk run cards follow in normal flow below the list, showing up to two desks.
- **Open trades:** show up to three positions when three or fewer exist. With four or more, show the three positions with the largest absolute live P&L and a **+N more open** chip. Long names are truncated with an ellipsis while price and P&L numbers remain readable.
- **Desks:** show up to two desks; if more desks exist, indicate the remainder with a **+N more desks** chip. **What's moving:** show the five largest one-hour moves, with long names truncated. **How it works:** all six steps remain visible in compact single-column rows, followed by the closing note. Scout description: HUNTER: crypto · ORACLE: stocks · MINER: gold. **Chart:** keep the chart heading on one line and the chart inside its box.
- If unusual data still exceeds a scene after these limits, uniformly scale only that scene's content to fit, without overlapping the ticker. Recalculate after rendering, font loading and layout changes.
- **Ticker:** always visible in every scene, at x 48–900, y 1236–1332 normally, with a stacking level above the scenes. Keep an opaque dark rounded background. Cycle every four seconds through groups of whole market-price items, chosen by measuring their widths, and loop to the first group. Use a short opacity fade between groups and soft internal gradient fades at both ends; no item is displayed cut off at an edge. Render only the current small group, without a large animated or masked layer. If no price data exists, show "Loading prices…".
- **Desktop and phone:** fit the entire canvas to the smaller of the layout viewport and the visible viewport, including short iPhone in-app browsers with toolbars. Refit on resize, visual-viewport changes, orientation changes and return to the page. The ticker remains in its canvas safe area in all viewports.

#### Tap to turn on sound

- A real button labeled **Tap to turn on sound** appears only when `?sound=1` is set or the URL requests a recognized music track, and the requested audio has not started because the AudioContext is locked (or music has not started). It is absent without those parameters and when autoplay already works. Unknown music-only values remain silent, as before.
- The normal ticker ends at y 1332 and the bottom TikTok zone begins at y 1344, so there is no free band beneath it. The large area below that is reserved for TikTok comments. While the button is visible, place the ticker and button side by side so the scene area keeps almost its full size. Shorten the scene area by only 16 px, ending at y 1200. Ticker: x 48–448, y 1214–1338, with each price item stacked into two lines.
- The button is to the right of the ticker: x 462–900 (438 px), y 1214–1340 (126 px tall). Its label may wrap onto centered lines. It stays within x 48–900 and y 192–1344, covers no content, and remains tappable during alerts. On desktop the same canvas coordinates apply; on a 390 px phone the button is about 158 × 45.5 CSS px.
- Style: a rounded pill (radius 999 px), dark #050a14 backing with the banner plate texture, a thin teal-to-violet-feeling teal border and soft outer glow. Cream Inter text, 36 px, weight 600. A simple SVG speaker icon in teal, with rounded strokes. No runes or symbols. Keyboard focus uses a rounded outer ring.
- Tapping anywhere still unlocks audio. The button resumes AudioContext, starts requested music, and plays the `open` sound once at low gain (0.22) without triggering a crow reaction. Tapping elsewhere also confirms the initial unlock.
- Hide with a 450 ms opacity fade only after the AudioContext is running and any requested music has started. Restore the normal scene and ticker layout after the fade, to avoid overlap during the transition.
- If unlocking, music loading or confirmation audio fails, keep the button visible and change its text to **Sound blocked — check silent switch / volume**. Allow another tap to retry.
- Music gain remains 0.35, ducking to 0.18 under alerts. Reduced motion keeps a short opacity fade but removes other transitions.

### Query parameters
- `?scene=N` (1-6) pins one scene. `?speed=seconds` sets scene length (minimum 3). `?guides=1` shows safe-zone guides. `?sound=1` enables the chime.

### Visual style, typography, colors
- Same cinematic midnight background as the dashboard: #040812 with soft radial glows (#12304b top left, #0d3d40 upper center, #302454 top right), faint film grain. Cards are smoked glass (rgba(12,22,40,.82)), 1px rgba(145,177,210,.18) border, asymmetric radii 44px 36px 44px 36px, soft shadow.
- Type: Inter for text, JetBrains Mono for numbers and the clock. Minimum text size on the canvas 26px so it stays readable on a phone stream.
- Colors: txt #f1f0e8, mut #acb9cb, grn #6ce5b5, red #ff8190, amb #f4c779, Hyperliquid teal #65d8d0, Alpaca/US violet #bfa5ff, paper pill #ffd85c on #241c00.

### Data
- Snapshot `data/snapshot.json` re-read every 60 s: desks (balance, start, equity, wins, losses), positions (qty, entry, stop, tps, side), trades.
- Live in the browser every 8 s, same public sources as index.html: Hyperliquid `allMids` (main and xyz dex), Alpaca keyless crypto quotes, CNBC stock quotes, Coinbase public tickers. 1h change from public candles every 60 s, falling back to snapshot 1h change.
- Equity per desk = realized balance + live unrealized P&L of its open positions (same as the dashboard); falls back to snapshot equity.

### Motion and accessibility
- `prefers-reduced-motion`: no count-up, no sliding, no ticker scroll, no travelling pulse; scenes switch with a simple fade.
- Page is read-only and paper-only. `noindex` like the dashboard.

### Desktop and phone behavior
- Desktop / LIVE Studio browser source: set the source to 1080 x 1920 and the canvas fills it exactly.
- Landscape windows: canvas fits by height, letterboxed left and right.
- Phone browser or phone screen share: canvas fits by width, letterboxed top and bottom; all text scales with it.

### Built notes (Dec 30, 2026)
- Header strip uses two rows inside the safe area: LeloSkeelo wordmark and handle on the left with the live dot and CT clock on the right, and the paper-trading pill on the row beneath, because all three did not fit on one row within the 852px safe width.
- The amber "data catching up" pill sits at the lower right of the hero card.
- Chart scene draws a smooth 5-minute close line (not candles), per the organic-shapes rule.
- "How it works" shows six steps; the Scouts step names all three scout bots (HUNTER, ORACLE, MINER), so all seven pipeline bots appear.
