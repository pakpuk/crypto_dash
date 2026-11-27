# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

- `npm run dev`: start the Vite dev server
- `npm run build`: production build into `dist/` (the README spells it `npm run Build`, which is wrong; scripts are case-sensitive)
- `npm run preview`: serve the production build
- `npm run lint`: run ESLint (flat config in `eslint.config.js`, with the react-hooks and react-refresh plugins)

There is no test framework or test script.

## Architecture

A React 19 + Vite single-page app that shows cryptocurrency data from the public CoinGecko API. It is plain JSX with no TypeScript and no state library. Styling lives in one global stylesheet, `src/index.css`.

**Routing** uses `react-router` v7 in declarative mode: `BrowserRouter` in `src/main.jsx`, and `<Routes>` in `src/App.jsx` (`/`, `/about`, `/coin/:id`, `*`). Import from `react-router`, not `react-router-dom`.

**Data flow**
- `App.jsx` owns the coin-list state (`coins`, `limit`, `filter`, `sortBy`, `loading`, `error`). It passes all of it, including the setters, down to `pages/home.jsx` as props. Only a change to `limit` triggers a refetch.
- Filtering by name/symbol and sorting happen on the client in `home.jsx`. Sorting only reorders the coins already fetched; it does not change the API `order` param, which is fixed at `market_cap_desc`.
- `pages/coin-details.jsx` and `components/CoinChart.jsx` each fetch their own data, using `useEffect` and local `useState`. The chart fetches the 7-day `market_chart` and renders it with `react-chartjs-2` on a time x-axis (`chartjs-adapter-date-fns`). Chart.js modules must be registered explicitly with `ChartJS.register(...)`.

**API configuration** comes from Vite env vars in `.env`. That file is committed and holds no secrets.
- `VITE_COINS_API_URL`: the `/coins/markets` endpoint, with `?vs_currency=...` already included. `App.jsx` adds more params with `&`, so the base URL must keep its query string.
- `VITE_COIN_API_URL`: the `/coins` base. Code adds `/${id}` and `/${id}/market_chart?...` to it.

Every fetch follows the same pattern: inline `fetch` inside `useEffect`, `try/catch/finally` that sets `loading` and `error`, and a shared `components/Spinner.jsx` while loading.
