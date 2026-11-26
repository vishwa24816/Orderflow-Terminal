# Orderflow Terminal

A single-file, dependency-free crypto order-flow terminal. It streams live market data from Binance's public WebSocket and REST APIs and renders a **footprint / order-flow chart** in the style of Dhan's DEXT T3 terminal: aggressive buy and sell volume at each price level inside every candle, with Delta, Point of Control (POC), Value Area (VAH/VAL), and imbalance highlights.

> Front-end demo only. It is read-only: no account, no API key, no order placement.

---

## Table of contents

1. [Quick start](#quick-start)
2. [What it shows](#what-it-shows)
3. [Data sources](#data-sources)
4. [How the order flow is computed](#how-the-order-flow-is-computed)
5. [The footprint metrics](#the-footprint-metrics)
6. [UI walkthrough](#ui-walkthrough)
7. [Architecture](#architecture)
8. [Configuration](#configuration)
9. [Limitations and known behavior](#limitations-and-known-behavior)
10. [Troubleshooting](#troubleshooting)

---

## Quick start

The whole app is one file: `index.html`. No build step, no npm, no dependencies.

Because the page uses `fetch` and WebSockets, serve it over HTTP rather than opening it as a `file://` path.

```powershell
# from this folder
python -m http.server 8080 --bind 127.0.0.1
```

Then open <http://127.0.0.1:8080/index.html> in a browser.

Verify it is working:

- The two dots in the header turn green: `WS: live · BTC/USDT` and `API: synced`.
- The chart fills the screen and shows 16 candles with order-flow tables.
- The numbers tick in real time.

Any static server works (`npx serve`, `python3 -m http.server`, IIS, etc.). There is no backend of our own — all data comes directly from Binance in the browser.

---

## What it shows

- **Header** — brand, asset selector dropdown (BTC, ETH, SOL, BNB, XRP, DOGE against USDT), last price with 24h change flash, 24h high / low / volume, WS + API status indicators, and the Order Book drawer toggle.
- **Full-screen chart** — 16 one-minute candles. Each candle is a bordered panel with:
  - a header showing **Delta (Δ)** for that candle,
  - four price rows between the candle's low and high,
  - **sell volume** (red) on the left and **buy volume** (green) on the right at each price level,
  - the candlestick itself in the center,
  - **POC** row highlighted orange, **Value Area** shaded blue, and imbalance rows tinted by side.
- **Sliding drawer** — the Order Book panel (live depth + recent trades) slides in from the right. Clicking a candle swaps it for a **Candle Trade Summary** with O/H/L/C, volume, delta, POC, VAH/VAL, and a per-price buy/sell/delta ladder.
- **Last-price line** — dashed line and price tag at the current market price.

---

## Data sources

Everything comes from Binance public endpoints. No key is required.

### WebSocket — `wss://stream.binance.com:9443/stream?streams=...`

One combined socket carries:

| Stream | Purpose |
|---|---|
| `<symbol>@ticker` (all 6 symbols) | 24h price, change, high, low, quote volume for the header and asset menu |
| `<symbol>@depth20@100ms` | Full top-20 order book for the drawer |
| `<symbol>@aggTrade` | **The order-flow source** — aggregated executed trades with aggressor side |
| `<symbol>@kline_1m` | Live 1-minute candle updates (in-progress candle updates in place) |

### REST — `https://api.binance.com/api/v3/...`

| Endpoint | Purpose |
|---|---|
| `/ticker/24hr?symbols=[...]` | Seeds 24h stats and is re-polled every 10s alongside the socket |
| `/depth?symbol=...&limit=20` | Seeds the order book snapshot before depth updates arrive |
| `/trades?symbol=...&limit=12` | Seeds the recent-trades tape |
| `/klines?symbol=...&interval=1m&limit=16` | Seeds the 16 candles of chart history |
| `/aggTrades?symbol=...&limit=1000` (paginated by `fromId`) | Seeds ~16 minutes of real executed trades so historical candles also show footprints |

REST and WebSocket run **concurrently**: the socket provides the live stream, while the REST poll reconciles 24h statistics every 10 seconds. The two small dots in the header report each source independently.

---

## How the order flow is computed

### 1. Aggressor side

Each `@aggTrade` event contains `m` ("is buyer maker"). If `m = true`, the buyer was passive and the **seller was the aggressor**. Therefore:

```js
aggressorBuy = !d.m
```

This matters: we measure **executed aggression**, not bid/ask intent. Bid/ask depth can appear and disappear in milliseconds; a printed trade is market reality.

### 2. Bucketing

Trades are grouped by 1-minute candle open time and by price level:

```js
key   = floor(tradeTime / 60000) * 60000
bin   = floor((price - candleLow) / (candleHigh - candleLow) * FLOW_BINS)
```

`FLOW_BINS = 4`, so each candle's high–low range is split into four limit-price zones. Bin 0 is the lowest price zone; bin 3 the highest.

For each `(minute, bin)` we accumulate:

- `buy.qty[b]` / `sell.qty[b]` — quantity in the **base asset** (BTC, ETH, …)
- `buy.cnt[b]` / `sell.cnt[b]` — number of aggressive fills

Volumes are always displayed in the base asset, with the unit stated in the chart legend.

### 3. Historical seeding

On load (and on symbol switch), `fetchAggHistory()` walks back through `/aggTrades` using `fromId` pagination (max 1000 per request, up to 16 pages). Those historical trades are replayed through the same `addFlow()` function, so older candles show footprints too. Live trades then keep updating the newest candle in place.

### 4. Rendering

`drawChart()` draws each candle as a panel:

- bar width ∝ `qty[b] / maxQtyInThisCandle` (per-candle scaling, so every candle is readable),
- red bars grow leftward from the candle (sell), green bars rightward (buy),
- the limit price for each row is the midpoint of that bin's price range.

---

## The footprint metrics

These are computed on the fly by `flowStats(candle)` from the accumulated buy/sell arrays.

| Metric | Definition | Visual |
|---|---|---|
| **Delta (Δ)** | `sum(buy.qty) − sum(sell.qty)` for the candle. Positive = buyers more aggressive. | Colored value in each candle header (green/red) |
| **POC** (Point of Control) | Price level with the highest combined volume (`buy + sell`) in the candle. | Orange highlight + `POC` label on that row |
| **VAH / VAL** (Value Area) | expanding outward from the POC until ~70% of the candle's total volume is covered; upper boundary = VAH, lower = VAL. | Blue shaded band across those rows |
| **Imbalance** | A level where one side's volume is ≥ 3× the other's. | Row tinted green or red |

A useful reading: if price closes green but Delta is strongly negative, buyers were actually weak and sellers were absorbing near the highs — a potential trap. That is the same "see inside the candle" idea DEXT T3's Order Flow promotes.

---

## UI walkthrough

- **Change asset**: click the `BTC/USDT ▼` button in the header → dropdown shows all six pairs with live prices and 24h change → click one. The chart, units, and streams all switch together.
- **Order book**: click `Order Book ▤` in the header. A right-side drawer slides in with live depth (asks above, bids below, mid-price in the middle) and the recent-trades tape. Click `×` to close.
- **Candle Trade Summary**: click any candle on the chart. The drawer switches to a summary with:
  - Time, O/H/L/C, total volume, Delta, POC, VAH/VAL,
  - a price-by-price ladder: Price | Buy | Sell | Delta, descending from high to low, with the POC row highlighted.
  Click `Order Book ▤` in the header to return to the depth view.
- **Status dots**: green = source healthy. Red = disconnected; the socket auto-retries with a single guarded timer.

### Mobile

The layout is responsive (breakpoint at 700px):

- Header wraps into multiple rows without horizontal scrolling; the asset button, price, and stats stay readable.
- The chart shows **8 candles instead of 16** on narrow screens so each footprint remains legible, with slightly compact fonts and padding.
- The Order Book drawer becomes full-width (`min(360px, 100vw)`).
- The asset dropdown is right-aligned to stay inside the viewport.
- Tap a candle to open the Candle Trade Summary, same as clicking on desktop.
- Uses `100dvh` and a flex body so the chart always fits the visible screen height, including mobile browser chrome.

---

## Architecture

The entire app lives in `index.html`:

```
<style>   theme, header, chart, drawer, summary
<body>    header → layout(chart + drawer)
<script>  (() => { ... })()   — one IIFE, no globals leaked
```

Key state (all inside the IIFE):

| Name | Type | Purpose |
|---|---|---|
| `tickers` | object | latest 24h ticker per symbol |
| `charts` | object | `symbol → [candle]`, up to `MAX_CANDLES` |
| `flows` | object | `symbol → Map(minuteOpenTime → flow record)` |
| `bookState` | object | current merged bid/ask Maps for the order book |
| `current` | string | active symbol |
| `ws` | WebSocket | the single combined socket |
| `seedGen` | number | generation guard so a stale seed can't overwrite a newer symbol's data |

Main functions:

- `connect()` / `scheduleReconnect()` — socket lifecycle with a single retry timer; only closes sockets that are open/connecting and detaches their old close handler to avoid reconnect thrash.
- `switchSymbol(sym)` — resets state, re-seeds history, and reconnects with the new symbol's streams.
- `onTicker`, `onDepth`, `onTrade`, `onKline` — stream event handlers.
- `addFlow()` — the footprint accumulator.
- `flowStats()` — Delta / POC / value area / imbalance derivation.
- `drawChart()` — canvas renderer; also records `panelRects` hit regions for click-to-summary.
- `showCandleSummary()` — builds the summary panel HTML.
- `seed()` / `fetchAggHistory()` / `pollApi()` — REST bootstrap and concurrent polling.

No third-party libraries, frameworks, or charting packages are used — including for the canvas drawing.

---

## Configuration

All knobs are constants near the top of the `<script>`:

| Constant | Default | Meaning |
|---|---|---|
| `SYMBOLS` | BTC, ETH, SOL, BNB, XRP, DOGE | pairs to track (all quoted in USDT) |
| `MAX_CANDLES` | `16` | number of 1m candles stored and displayed |
| `FLOW_BINS` | `4` | price levels per candle in the footprint |
| `MINUTE` | `60000` | candle duration in ms (fixed to 1m) |
| `BASE` | Binance combined stream URL | WebSocket endpoint |

Time frame is intentionally fixed to 1m — there is no timeframe selector.

`pricePrec()` and `amtPrec()` control decimal formatting per symbol; `baseAsset()` derives the unit label (`BTC`, `ETH`, …) from the symbol name.

---

## Limitations and known behavior

- **1-minute only.** The chart is fixed to 1m candles.
- **4-level footprint.** Each candle's high–low range is approximated with 4 bins, not a tick-by-tick ladder at every exchange price tick.
- **~16 minutes of historical flow.** `/aggTrades` is capped at 1000 records per request, so the seed covers roughly 16 minutes. Older candles show candles without footprints until the page has been open long enough to accumulate them (but here only 16 candles are shown, so the seeded window covers the full view at load).
- **Brief `[1/1]` state after switching assets.** While the REST seed is in flight the chart can show a single candle; it fills to 16 within a few seconds.
- **Public endpoints only.** No order entry, positions, or private account data.
- **Network dependent.** Binance may geo-block or rate-limit some regions; if both dots go red, the app cannot fetch data from this browser.
- **Value area** is computed by expanding from the POC until ~70% of the 4-bin volume is covered — an approximation of the standard 70% volume profile rule.
- **Order book depth** uses a REST snapshot plus differential updates; stale updates older than the snapshot are dropped.

---

## Troubleshooting

| Symptom | Likely cause / fix |
|---|---|
| Both dots red | Browser cannot reach `api.binance.com` / `stream.binance.com` (network, firewall, geo-block). Check the browser console. |
| Page shows source code instead of the app | You opened the file directly; serve it over HTTP as shown in [Quick start](#quick-start). |
| Dropdown hidden behind chart | Already fixed: header has `position: relative; z-index: 30` and no `overflow: hidden`. |
| Canvas looks blurry | It scales by `devicePixelRatio`; check that browser zoom is at 100%. |
| Chart briefly shows `[1/1]` after switching symbol | REST seed still paginating aggTrades; wait a few seconds. |
| "WebSocket is closed before the connection is established" in console | Harmless one-time log when switching symbols/timeframes; the guarded reconnect logic prevents a retry loop. |

---

## Legal / disclaimer

Data is provided by Binance. This project is an educational front-end demonstration. Nothing here constitutes investment advice or a trading system. Use at your own risk.
