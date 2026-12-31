# Changelog

## v1.0.0

Initial public release of **ShardCoinflip** (Official ShardMarket Addon).

### Highlights
- **Hard Dependency on ShardMarket**: Hooks cleanly into `ShardMarketAPI` for atomic CAS escrow, payouts, and refunds.
- **Universal `1.8.8` – `26.1.x` Support**: Single Java 8 JAR supporting Spigot, Paper, Purpur, and Folia.
- **Zero-Dupe Coinflip Engine**: Atomic `tryClaim()` anti-double-accept locks, 300ms macro guard, automatic quit/expiry/shutdown refunds, overflow protection, and `SecureRandom` 50/50 fairness.
- **Coin-Gold GUIs**: 54-slot Coinflip Lobby with player heads, 27-slot visual Bet Builder, and live 27-slot decelerating flip animation with 5-second auto-close.
- **Offline Rejoin Results & Stats**: Delivers missed win/loss results on rejoin, tracks full stats in async `stats.yml`, and exposes `%shardcoinflip_*%` PlaceholderAPI placeholders.
- **Built-in Discord Webhooks**: Sends clean Coin-Gold win & bet embeds with the player's real in-game Minecraft skin head.
