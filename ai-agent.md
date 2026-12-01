# AI Agent

AI Agent has two modes: Copilot and Auto.

## Copilot

Copilot reads live market context and prepares a signal card. A signal can include:

- market,
- direction,
- entry zone,
- invalidation,
- target,
- leverage suggestion,
- size suggestion,
- reasoning based on visible inputs such as price, funding, open interest, order book imbalance, candles, RSI, and ATR.

Copilot only prepares an order. It prefills the trade panel; the user still reviews, confirms, and signs.

## Auto

Auto is a guarded mode for an approved agent wallet. It must not run unless:

- the agent wallet is approved,
- market whitelist is set,
- max position size is set,
- max leverage is set,
- max daily loss is set,
- max trades per day is set,
- stop-loss requirement is configured,
- the user explicitly arms it.

Auto includes a kill switch that stops activity immediately.

## Risk warning

AI output is not financial advice and can be wrong. Start with Copilot and small size. Do not arm Auto until the limits, wallet approval, and kill switch behavior are understood.
