# Fees & Limits

Fees and limits depend on the venue.

## Hyperliquid perps

Perp fees, funding, margin rules, leverage caps, and minimum order values follow Hyperliquid market rules. Specter displays available estimates in the trade panel and confirmation flow, but Hyperliquid is the source of truth at execution time.

Key limits include:

- market maximum leverage,
- minimum order value,
- available margin,
- liquidation price,
- funding payments while a position is open.

## Elysium spot

Spot costs can include:

- network gas,
- pool swap fee,
- price impact,
- slippage.

Specter shows quote and minimum-received information before signing. If the quote moves outside your slippage setting, do not sign until you review the new quote.

## Specter fees

These docs do not claim a Specter platform fee. If a Specter fee is introduced later, it should be shown before signing and documented here.

## Practical rule

If the fee, slippage, leverage, or size looks surprising, stop and re-check. Small test trades are the safest way to learn a new flow.
