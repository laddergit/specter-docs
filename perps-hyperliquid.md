# Perps Hyperliquid

Perps Hyperliquid is the perpetual futures area powered by Hyperliquid market data and wallet-signed exchange actions.

## Market data

Specter reads public Hyperliquid data for:

- markets and metadata,
- mark and index prices,
- 24h change and volume,
- open interest,
- funding,
- candles,
- order book,
- recent trades,
- account positions and open orders when a wallet is connected.

## Order flow

A perp order follows this path:

1. Select a market.
2. Choose Buy or Sell.
3. Choose Market or Limit.
4. Set leverage within the market maximum.
5. Enter size.
6. Review the confirmation panel.
7. Sign with the wallet or approved agent wallet.
8. Specter submits the signed action to Hyperliquid.
9. Positions, orders, and balances refresh.

## Confirmation panel

Before signing, Specter shows the venue, market, side, size, price, leverage, estimated liquidation price when available, fees, and the action summary.

If signing fails or Hyperliquid rejects the action, Specter stops. It does not silently retry.

## Limits

- Minimum order value follows Hyperliquid rules, including the $10 minimum where applicable.
- Leverage is capped by each market's maximum.
- TP/SL is not part of the current single-order flow.

## Current proof status

Perps execution is implemented as wallet-signed mainnet flow, but the first small live order is still pending. Do not treat it as live-proven until that order is completed and verified.
