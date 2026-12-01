# Onboarding

## 1. Open Specter

Open the Specter terminal and choose the area you want to use: Spot, Perps, Launch Radar, TradeLine, or AI Agent.

## 2. Connect a wallet

Connect an EVM wallet for Hyperliquid perps and Elysium spot actions. Specter reads public account data after connection. Signing only happens when you approve an action.

Never enter a seed phrase or private key into Specter. Specter will never ask for one.

## 3. Check the venue

Before trading, confirm which venue you are using:

- **Elysium spot** uses chain ID `99901`.
- **Hyperliquid perps** uses Hyperliquid account state and signed exchange actions.

## 4. Start small

For a first live test, use a small amount. Review the confirmation panel carefully:

- venue,
- market,
- side,
- size,
- price or slippage,
- leverage for perps,
- estimated fees,
- wallet address.

## 5. Confirm only when the summary matches

If any value looks wrong, cancel and fix it before signing. Specter does not auto-retry failed broadcasts.
