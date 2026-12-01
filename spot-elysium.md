# Spot Elysium

Spot Elysium is the token trading area for the Elysium chain.

## Data source

Specter uses the ElyScreener public token feed for discovery data such as token address, symbol, market cap, holders, top-10 holder concentration, pool venue, and pool metadata.

Feed data is useful for discovery, but execution still checks the chain directly.

## Execution route

Spot swaps are designed to route through official Uniswap contracts on Elysium:

- Uniswap V3 through SwapRouter02 and QuoterV2.
- Uniswap V4 through UniversalRouter and Permit2.

Specter does not use an unknown custom router for spot execution.

## Safety checks before execution

Before a swap can be sent, Specter checks:

- Elysium RPC is reachable.
- Chain ID is `99901`.
- Official contract code exists at the expected addresses.
- A real quote can be read.
- Pool liquidity exists for the selected route.
- The swap simulation succeeds.

If simulation reverts or shows unexpected movement, the swap is blocked.

## Approvals

Approvals are exact-amount by default. Specter should not request unlimited approvals unless the user explicitly chooses that path after a clear warning.

## Current proof status

The first small live Elysium swap from a user wallet is still pending. Treat spot execution as implemented but not yet live-proven until that test is completed.
