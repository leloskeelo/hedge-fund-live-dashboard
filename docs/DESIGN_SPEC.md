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
Cinematic midnight: deep navy and indigo shadows, soft teal and violet light, a few warm amber highlights. Resemble mist over dark water through diffuse radial gradients. Panels look like smoked glass, with cool moonlit edges and subtle colored glows. A very faint, static film-grain texture (opacity 3.5%) sits behind the content; dark vignette around the page edges. No images are published.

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
