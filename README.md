# CryptoFusion

<div align="center">

Frontend cryptocurrency dashboard built with plain HTML, CSS, and JavaScript.

Track market assets, save favorites, compare prices in multiple currencies, and watch live updates stream into a chart in real time.

<p>
  <img src="https://img.shields.io/badge/HTML-Static%20App-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML Static App">
  <img src="https://img.shields.io/badge/CSS-Custom%20UI-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="Custom CSS UI">
  <img src="https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=for-the-badge&logo=javascript&logoColor=111111" alt="Vanilla JavaScript">
  <img src="https://img.shields.io/badge/Chart.js-Live%20Reports-FF6384?style=for-the-badge" alt="Chart.js Live Reports">
</p>

</div>

---

## Overview

CryptoFusion is a browser-based crypto dashboard that runs entirely on the client side. It fetches market data from CoinCap, lets users manage up to five favorite coins, shows quick currency conversions for each asset, and renders live price movement for favorite coins through the Binance WebSocket stream.

There is no backend, no build pipeline, and no package installation required. Open the project in a browser through a simple static server and the app is ready to run.

## What The App Does

| Feature | Details |
| --- | --- |
| Market listing | Loads up to 102 crypto assets from the CoinCap API |
| Search | Filters coins by name or symbol in real time |
| Favorites | Saves up to 5 favorite coins in `localStorage` |
| More Info | Shows current coin value in `USD`, `EUR`, and `ILS` |
| Live Reports | Streams favorite coin prices from Binance into a live Chart.js line chart |
| About tab | Displays a short project story and author section |
| Loading state | Uses a global spinner while remote data is loading |

## Tech Stack

- `index.html` for the application shell and Bootstrap tab layout
- `style.css` for the custom layout, responsive behavior, and visual styling
- `app.js` for API calls, caching, rendering, favorites management, live chart logic, and tab behavior
- Bootstrap 5 via CDN
- Chart.js via CDN
- Browser `localStorage`
- Binance WebSocket streaming

## Project Structure

```text
.
├── app.js
├── index.html
├── README.md
├── style.css
└── images/
    └── my-image.JPG
```

## Quick Start

### Option 1: Python

```bash
python3 -m http.server
```

### Option 2: Node

```bash
npx serve .
```

Then open the local server URL in your browser.

## How It Works

### Home

- Fetches crypto assets from CoinCap
- Renders the coin list as cards
- Lets users search by coin name or symbol
- Lets users mark favorites with a toggle switch

### Favorite Limit

- Users can keep up to 5 favorite coins
- If a sixth coin is selected, a Bootstrap modal opens
- The modal lets the user remove one current favorite and replace it with the new selection

### More Info

- Each card includes a `More Info` button
- On click, the app loads the latest USD exchange rates
- The selected asset price is displayed in:
  - `USD`
  - `EUR`
  - `ILS`

### Live Reports

- Uses saved favorites from `localStorage`
- Maps each coin symbol to a Binance `usdt` pair
- Opens a Binance WebSocket stream for the selected favorites
- Displays live price movement in a Chart.js line chart

### Local Caching

- API responses are cached in `localStorage`
- Cache lifetime is currently `30 seconds`
- Favorites are also persisted in `localStorage` under `favCoins`

## External Services

### CoinCap API

Used for the main asset list.

```text
https://rest.coincap.io/v3/assets?limit=102
```

### ExchangeRate API

Used to convert coin values from USD into EUR and ILS for the `More Info` tooltip.

```text
https://v6.exchangerate-api.com/v6/9e397f3742bcda220e43f433/latest/USD
```

### Binance WebSocket

Used for live favorite-coin streaming in the `Live Reports` tab.

```text
wss://stream.binance.com:9443/stream?streams=...
```

## Notes For Developers

- This is a fully static frontend project
- API keys are currently embedded in the client-side code
- Favorites are stored by coin `name`, not by API `id`
- The live chart is created when the `Live Reports` tab is opened
- Search is available on the `Home` tab and hidden on the other tabs

## Current Limitations

- Client-side API keys are visible in the browser
- Live reports depend on Binance symbol compatibility for each saved coin
- The app does not include automated tests
- The page title in `index.html` is still generic and can be improved separately

## Why This Project Is Useful

CryptoFusion is a solid small-scale frontend project for practicing:

- DOM rendering and event handling
- API integration and client-side caching
- `localStorage` state persistence
- Bootstrap UI patterns
- Chart-based data visualization
- WebSocket-driven live updates

## Next Improvements

- Move secrets behind a backend proxy
- Add better error states for unsupported live-report symbols
- Add a real project favicon and browser title
- Improve accessibility labels and keyboard flow
- Add tests for favorites, caching, and search behavior

---

Built as a hands-on crypto dashboard project focused on real data, interactive UI behavior, and live browser-side updates.
