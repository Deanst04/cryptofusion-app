# CryptoFusion

CryptoFusion is a client-side cryptocurrency dashboard built with plain HTML, CSS, and JavaScript. It displays a list of coins, lets users mark up to five favorites, shows exchange-rate-based price details, and renders a live chart for favorite coins through a Binance WebSocket stream.

This project runs entirely in the browser. There is no backend, no build step, and no package manager setup in this repository.

## Project Goals

- Show a grid of cryptocurrency assets fetched from CoinCap
- Allow users to search coins by name or symbol
- Let users store up to 5 favorite coins in `localStorage`
- Show more price information in USD, EUR, and ILS
- Render live price updates for favorite coins in the "Live Reports" tab
- Present a simple About section with project information

## Tech Stack

- `index.html`: application markup and Bootstrap tab layout
- `style.css`: custom page layout, grid styling, and component styling
- `app.js`: all application logic, API access, caching, rendering, favorites handling, live chart logic, and About tab rendering
- Bootstrap 5.3.7 via CDN
- Chart.js via CDN
- Browser `localStorage`
- Binance WebSocket stream

## Repository Structure

```text
.
├── app.js
├── index.html
├── README.md
├── style.css
└── images/
    └── my-image.JPG
```

## How To Run

Because the app is fully static, you can run it by serving the repository directory with any local static server and opening `index.html` in the browser.

Examples:

```bash
python3 -m http.server
```

or

```bash
npx serve .
```

Then open the local URL from the server in your browser.

## External Services Used

### 1. CoinCap REST API

Used to load the initial list of coins:

```text
https://rest.coincap.io/v3/assets?limit=102
```

This request uses a bearer token defined directly in `app.js`.

### 2. ExchangeRate API

Used when the user clicks "More Info" on a coin card:

```text
https://v6.exchangerate-api.com/v6/9e397f3742bcda220e43f433/latest/USD
```

The response is used to convert the selected coin price from USD into EUR and ILS.

### 3. Binance WebSocket

Used in the "Live Reports" tab for favorite coin price streaming:

```text
wss://stream.binance.com:9443/stream?streams=...
```

Each selected favorite coin is mapped to a Binance pair in the format:

```text
<symbol-lowercase>usdt
```

Example: `btcusdt`

## Application Structure

## `index.html`

`index.html` defines the entire application shell:

- Header with the `CryptoFusion` brand
- Bootstrap pill navigation with 3 tabs:
  - `Home`
  - `Live Reports`
  - `About`
- Search input shown near the tab navigation
- Home tab container: `#coins-grid`
- Live Reports chart canvas: `#liveChart`
- About tab container: `#about-section`
- Global loading spinner: `#loading-spinner`
- Bootstrap modal: `#favLimitModal`

### Important DOM IDs

- `#coins-grid`: main target for coin card rendering
- `#search-input`: search/filter input
- `#pills-home-tab`: Home tab trigger
- `#pills-live-reports-tab`: Live Reports tab trigger
- `#pills-about-tab`: About tab trigger
- `#liveChart`: Chart.js canvas
- `#about-section`: About tab content target
- `#favCoinsList`: modal list of current favorites
- `#newCoinName`: modal placeholder for pending new favorite

## `style.css`

`style.css` builds the layout and styling for the app:

- Uses CSS Grid on `body` with a 3-column structure
- Keeps left and right empty `aside` columns for page spacing
- Styles the header, logo, and page title
- Aligns navigation and search in a shared container
- Renders the Home tab as a 3-column card grid
- Styles the loading spinner overlay
- Styles the no-results state
- Styles the live chart container and About tab image

### Notable Layout Decisions

- `body` uses:
  - `grid-template-columns: 1fr 4fr 1fr`
  - `grid-template-rows: auto auto 3fr`
- The main content is intentionally centered in the middle column
- `#coins-grid` uses `repeat(3, 1fr)` for a fixed 3-column card layout
- `#liveChart` is capped with `max-height: 50vh`

## `app.js`

`app.js` contains a single immediately invoked async function expression:

```js
(async () => { ... })()
```

This isolates the app logic and runs it as soon as the script loads.

## Constants

At the top of the file:

- `API_KEY`: CoinCap API bearer token
- `CACHE_AGE_IN_SECONDS = 30`: local cache duration for fetched data
- `FAV_COINS_KEY = "favCoins"`: `localStorage` key for favorites

## Main Runtime Flow

When the page loads:

1. `getData(...)` is called once inside an initial `try/catch`
2. `display102Coins()` runs
3. `display102Coins()` calls `loadCoins()`
4. `loadCoins()` calls `getData(...)`
5. The returned coins are saved in `allCoins`
6. `renderCoins(allCoins)` builds the coin cards in the Home tab
7. Event listeners handle:
   - favorites changes
   - tooltip / exchange-rate fetches
   - search filtering
   - tab switching
   - live chart startup
   - About tab content rendering

## Data and State

### In-memory state

- `allCoins`: holds the current full list of loaded coin objects
- `liveChartInstance`: active Chart.js instance
- `liveSocket`: active Binance WebSocket connection

### Browser storage

`localStorage` is used for two things:

1. API response caching
2. Favorite coin persistence

#### Cache entries

The cache key is the request URL itself.

Stored object shape:

```js
{
  data: JSON.stringify(data),
  createdAt: new Date()
}
```

#### Favorite entries

The favorites list is stored under:

```js
"favCoins"
```

Value shape:

```js
["Bitcoin", "Ethereum", "Solana"]
```

Favorites are stored by coin `name`, not by `id` or `symbol`.

## Function Reference

### `getData(url, apiKey)`

Purpose:

- Fetches data from a remote endpoint
- Reuses cached data from `localStorage` if it is younger than 30 seconds

Behavior:

- Reads `localStorage.getItem(url)`
- If cache is fresh:
  - shows the loading spinner briefly
  - returns cached data
- Otherwise:
  - fetches from the network with `Authorization: Bearer <apiKey>`
  - stores the response in `localStorage`
  - returns the fresh response

Notes:

- Cached responses are stored in a mixed format where `data` is stringified separately
- `loadCoins()` compensates for that shape later

### `loadingSpinner(id, displayStyle)`

Purpose:

- Generic helper to show or hide an element by ID

Used by:

- `showLoading()`
- `hideLoading()`

### `showLoading()` / `hideLoading()`

Purpose:

- Toggle the `#loading-spinner` visibility

### `renderCoins(coins)`

Purpose:

- Builds and injects all Home tab coin cards

Rendered content per coin:

- coin symbol
- favorite toggle switch
- coin name
- `More Info` button

Also attaches event listeners for:

- `.fav-toggle`
- `.more-info-btn`

Favorite logic inside this function:

- Reads persisted favorites from `localStorage`
- Pre-checks switches for stored favorites
- Enforces the maximum of 5 favorites
- Opens the Bootstrap modal if the limit is exceeded

Tooltip logic inside this function:

- Fetches latest USD exchange rates when `More Info` is clicked
- Calculates:
  - coin price in USD
  - coin price converted to EUR
  - coin price converted to ILS
- Shows the values in a Bootstrap tooltip

### `showTooltip(element, message, duration = 5000)`

Purpose:

- Creates and shows a Bootstrap tooltip for a button
- Automatically disposes the tooltip after a delay

### `loadCoins()`

Purpose:

- Fetches coin data and returns the normalized array used by the UI

Behavior:

- Shows spinner
- Calls `getData("https://rest.coincap.io/v3/assets?limit=102", API_KEY)`
- Normalizes the cached/live response shape
- Returns the `data` array
- On failure, renders an error message inside `#coins-grid`

### `display102Coins()`

Purpose:

- Loads the initial coin list and renders it

Behavior:

- updates `allCoins`
- calls `renderCoins(allCoins)`

### Search input event listener

Purpose:

- Filters the already-loaded list of coins client-side

Matching rules:

- case-insensitive
- matches against:
  - `name`
  - `symbol`

If nothing matches, the app renders a `No coin was found` empty state.

### `toggleCoin(coinName)`

Purpose:

- Adds or removes a coin name from the favorites list in `localStorage`

Behavior:

- If the coin is not already present, it is added
- If it already exists, it is removed

### `show5CoinsLimitationModal(newCoinName)`

Purpose:

- Handles the case where the user tries to select a sixth favorite

Behavior:

- Reads the current favorite names
- Builds a modal list of existing favorites
- Lets the user uncheck one old favorite to replace it with the new coin
- Opens `#favLimitModal` using Bootstrap's modal API

### `replaceCoin(oldCoin, newCoin)`

Purpose:

- Replaces one saved favorite with another

Behavior:

- removes `oldCoin`
- adds `newCoin`
- saves the updated array to `localStorage`
- closes the modal
- re-renders the card grid

### `initLiveChart()`

Purpose:

- Initializes the live chart for the currently selected favorite coins

Behavior:

- Reads favorites from `localStorage`
- Maps each favorite coin name to its coin object in `allCoins`
- Converts the symbol to a Binance pair like `ethusdt`
- Builds a combined Binance stream URL
- Creates a Chart.js line chart
- Opens a WebSocket connection
- On each incoming trade:
  - parses the price
  - finds the correct dataset
  - appends a data point
  - keeps only the last 20 points
  - updates the chart

Important detail:

- The chart datasets are labeled by coin name
- Colors are generated dynamically with `getRandomColor()`

### `getRandomColor()`

Purpose:

- Generates a random RGB color with each channel capped below 200

Used by:

- `initLiveChart()` for dataset line colors

### `initAbout()`

Purpose:

- Injects the About tab content into `#about-section`

Rendered content:

- heading
- project description
- learning/personal notes
- technology summary
- author credit
- image from `images/my-image.JPG`

## UI Behavior

### Home tab

- Shows the grid of fetched coins
- Shows the search bar
- Supports favorite toggles and More Info tooltips

### Live Reports tab

- Hides the search bar
- Calls `initLiveChart()` when the tab becomes visible
- Streams live prices only for selected favorite coins

### About tab

- Hides the search bar
- Calls `initAbout()` when the tab becomes visible

## Favorite Coins Rule

The application allows a maximum of 5 favorite coins.

Enforcement logic:

- Selecting favorites 1 to 5 works normally
- Selecting a 6th favorite opens a modal
- The modal asks the user to remove one existing favorite
- Unchecking a listed favorite replaces it with the newly requested coin

## Caching Strategy

Coin list requests are cached in `localStorage` for 30 seconds.

Implications:

- repeated loads within 30 seconds avoid a new CoinCap request
- cache is browser-local
- the cache key is tied directly to the request URL

## Known Implementation Notes

- API keys are currently hardcoded in `app.js`
- The page `<title>` is still `Document` in `index.html`
- Bootstrap tooltips and modals depend on CDN-loaded Bootstrap JavaScript
- The app assumes a Binance `USDT` pair exists for each selected favorite symbol
- Favorites are keyed by coin name, which may be less stable than using a unique API id
- The chart starts when the Live Reports tab is opened, not on initial page load
- If no favorites are selected, the live stream URL becomes empty and the chart has no datasets to render
- Search is client-side only and works on the already-loaded 102-coin dataset

## File-by-File Reference

### `index.html`

- Loads Bootstrap CSS and JS from CDN
- Loads Chart.js from CDN
- Loads local `app.js` with `defer`
- Loads local `style.css`
- Defines all page containers used by the JavaScript code

### `style.css`

- Controls page layout
- Styles card grid, spinner, About image, and chart wrapper
- Uses a mostly desktop-oriented fixed grid

### `app.js`

- Fetches crypto assets
- Caches results
- renders cards
- manages favorites
- enforces favorite limit
- fetches conversion rates for tooltips
- creates the live chart
- opens and handles a Binance WebSocket
- injects the About content

### `images/my-image.JPG`

- Used only in the About tab by `initAbout()`

## Suggested Improvements

- Move API keys into a safer configuration layer
- Add mobile-responsive layout rules for the coin grid and navigation
- Use unique coin IDs instead of names for persistence
- Separate rendering, API, storage, and chart logic into modules
- Add empty-state handling for Live Reports when no favorites are selected
- Add cleanup when leaving the Live Reports tab to close the socket proactively
- Replace the generic document title with a project-specific title
- Add error UI for WebSocket failures, not only console logging

## Summary

This repository is a browser-only crypto dashboard centered around three user flows:

1. Explore and search coins
2. Save up to five favorites
3. Watch favorites update live on a chart

All of that behavior is implemented directly in `app.js`, rendered through containers defined in `index.html`, styled through `style.css`, and supported by one local image asset in `images/my-image.JPG`.

