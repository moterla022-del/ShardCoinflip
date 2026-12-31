# ShardCoinflip

**ShardCoinflip** is an official addon for [**ShardMarket**](https://github.com/moterla022-del/ShardMarket) bringing high-stakes, zero-dupe 50/50 Shard Coinflip wagering to Minecraft servers running **1.8.8 through 26.1.x** on **Spigot, Paper, Purpur, and Folia**.

> **Requirement:** Requires [**ShardMarket**](https://github.com/moterla022-del/ShardMarket) to run.
> **Note:** This repository hosts official documentation, default configuration previews, changelogs, release tags, and the public issue tracker. Source code and plugin binaries are not hosted here.

---

## Highlights

- **Zero-Dupe Atomic Escrow** — Wagers are deducted atomically via `ShardMarketAPI` before listing or joining. CAS claim locks prevent double-accept races, open bets auto-refund on quit/expiry/shutdown, and CSPRNG `SecureRandom` guarantees fair 50/50 outcomes.
- **Sleek Coin-Gold GUIs (`/cf`)** — 54-slot Coinflip Lobby with real player-head bet cards, 27-slot visual Bet Builder (pick wager & Heads/Tails with clicks — zero typing required), and a live 27-slot decelerating spin animation watched by both players simultaneously (auto-closes cleanly 5 seconds after landing).
- **Offline Rejoin Notices** — If a player disconnects mid-flip, the match still settles safely and notifies them of their win/loss in chat when they rejoin.
- **Configurable House Tax Sink** — Optional pot tax (`tax-percent`, default `5%`, set `0.0` to disable) to keep your Shard economy healthy.
- **Player Stats & PlaceholderAPI** — Tracks Wins, Losses, Win Rate, Total Wagered, Net Profit, Biggest Win, and Win Streak (`/cf stats` + `%shardcoinflip_*%` placeholders).
- **Built-in Discord Webhooks** — Async Coin-Gold Discord embeds showing the winner's real Minecraft skin head (supports Mojang & SkinsRestorer), wager, payout, and win streak.

---

## Documentation

- [Complete Config & AI Assistant Guide (`AI_GUIDE.md`)](AI_GUIDE.md)
- [Default `config.yml`](configs/config.yml) & [Default `messages.yml`](configs/messages.yml)
- [Changelog (`CHANGELOG.md`)](CHANGELOG.md)

---

## Compatibility

| Platform | Versions | Status |
| :--- | :--- | :--- |
| Spigot / PaperSpigot | `1.8.8` – `1.21.x` | Supported |
| Paper / Purpur | `1.13` – `26.1.x` | Supported |
| Folia | `1.20.x` – `26.1.x` | Fully Region-Safe |

**Required:** `ShardMarket`  
**Optional:** `PlaceholderAPI`
