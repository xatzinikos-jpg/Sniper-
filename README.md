# MEMESCORE SNIPE RADAR

Static mobile-friendly Solana launch monitor.

## Run locally
Open `index.html` in a modern browser. For best results use a local static server:
`python -m http.server 8000`

## Publish free with GitHub Pages
1. Create a **public** repository named `memescore-snipe-radar`.
2. Upload `index.html` and this README to the repository root.
3. In repository Settings → Pages, select **Deploy from a branch**, branch `main`, folder `/ (root)`, then Save.
4. The site will appear at `https://YOUR-USERNAME.github.io/memescore-snipe-radar/`.

## Data sources and limitations
- PumpPortal public WebSocket: new Pump.fun token events.
- DexScreener public token-pairs API: pair price, market cap/FDV, liquidity, rolling volume and transactions.
- No wallet connection, trading, API key, or paid data plan is used.
- Public endpoints may rate-limit or delay new pair indexing.
- The observed MC change starts at the first successful snapshot collected by this browser, not necessarily at token creation.
- This is a monitoring tool, not investment advice. It cannot reliably label activity as organic or identify a specific trading bot.
