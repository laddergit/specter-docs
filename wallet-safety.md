# Wallet & Safety

Specter is self-custody software. Your wallet signs. Your keys stay with you.

## Never share secrets

Never paste or upload:

- seed phrases,
- private keys,
- keystore JSON,
- authenticator secrets,
- recovery codes,
- wallet passwords.

Specter does not need them. Anyone asking for them is not helping you use Specter safely.

## Before signing

Check the confirmation summary:

- chain or venue,
- from address,
- to address or contract,
- asset,
- amount,
- spender if it is an approval,
- slippage or price,
- leverage for perps,
- estimated fee.

If the summary does not match your intent, reject the signature.

## Simulation first

For Elysium spot swaps, Specter simulates before broadcast. If simulation fails or shows unexpected movement, do not send the transaction.

## Approvals

Use exact-amount approvals by default. Unlimited approvals increase risk if a contract is compromised or misused.

## Agent wallet

An agent/API wallet can sign trading actions within its permissions. Treat it as sensitive. Approve it only when you understand the limits, and revoke or stop using it if anything looks wrong.

## No guarantees

Specter has not claimed an independent audit in these docs. Do not rely on Specter as audited or risk-free software.
