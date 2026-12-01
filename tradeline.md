# TradeLine

TradeLine is Specter's social layer for perps users. It is designed like a trading timeline: users can post trades, share PnL cards, follow other traders, and discuss setups.

## Features

TradeLine includes:

- feed posts,
- trade cards attached to posts,
- PnL summary cards,
- likes, comments, reposts, and shares,
- follow trader,
- follow a specific trade,
- friend requests,
- blocks,
- direct messages between accepted friends,
- clans and clan chat,
- Trade and Copy setup actions that prefill the perps panel.

Trade and Copy setup never auto-submit an order. The normal confirmation and signing flow still applies.

## Backend status

The real cross-user backend is built and deployed with wallet-signature login, profiles, posts, likes, comments, follows, friends, blocks, DMs, clans, and clan chat.

The backend is live at api.specterline.xyz and the client is wired to it. If the backend is unreachable, the client falls back to local preview storage and says so.

## Safety rules

- Blocked users are hidden from feed, DMs, and clan chat.
- DMs are gated by accepted friendship.
- Demo or preview content must be labeled clearly.
- Never share seed phrases, private keys, or wallet recovery material in posts or messages.
