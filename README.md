# ORBIT Crypto Intelligence — v1

Mobile-first static web app. This milestone implements Binance USD-M public market data:
- Initial 500-candle REST history
- Live kline WebSocket stream (updates current candle)
- Independent 24-hour ticker polling
- Exponential reconnect handling
- Responsive candlestick chart

## Run / publish
This is a static site. Upload `index.html` to a GitHub repository and enable GitHub Pages:
1. Create a public repository named `orbit-crypto-intelligence`.
2. Upload `index.html` to the repository root.
3. Open Settings → Pages.
4. Under Build and deployment, choose Deploy from a branch, branch `main`, folder `/root`, then Save.
5. Open the Pages URL on your phone.

No API key is needed. Requires internet access. Binance public endpoints may be unavailable in some regions/networks. Chart library is loaded from a CDN.

## Scope / limitations
This is milestone 1, not the full ORBIT roadmap. It does not yet include Bybit/OKX, derivatives analytics, order-flow tools, trade signals, alerts or backtesting. It does not place orders. WebSocket availability and endpoint responses must be tested on the user's network.
