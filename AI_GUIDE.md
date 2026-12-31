# ShardCoinflip Configuration & AI Assistant Guide

**ShardCoinflip** is an official addon for **ShardMarket** (`1.8.8` – `26.1.x` across Spigot, Paper, Purpur, and Folia). It strictly requires **ShardMarket** to run and uses `ShardMarketAPI` for atomic zero-dupe Shard escrow, refunds, and payouts.

---

## Commands & Permissions

| Command | Aliases | Permission | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `/coinflip` | `/cf`, `/shardcf`, `/scf` | `shardcoinflip.use` | `true` | Open the Coinflip Lobby GUI. |
| `/cf create [amount] [heads\|tails]` | `/cf <amount>` | `shardcoinflip.use` | `true` | Post a new Shard coinflip (or open the visual Builder GUI if no amount is passed). |
| `/cf cancel` | | `shardcoinflip.use` | `true` | Cancel your open coinflip and refund escrowed Shards immediately. |
| `/cf stats [player]` | | `shardcoinflip.use` | `true` | View wins, losses, win rate, total wagered, net profit, biggest win, and win streak. |
| `/cf toggle` | | `shardcoinflip.use` | `true` | Toggle chat announcements for new bets and big wins. |
| `/cf help` | | `shardcoinflip.use` | `true` | Show clickable command directory. |
| `/cf reload` | | `shardcoinflip.admin` | `op` | Reload `config.yml` and `messages.yml`. |

---

## PlaceholderAPI Placeholders (Optional)

| Placeholder | Example | Description |
| :--- | :--- | :--- |
| `%shardcoinflip_wins%` | `14` | Total Coinflip wins. |
| `%shardcoinflip_losses%` | `9` | Total Coinflip losses. |
| `%shardcoinflip_winrate%` | `60.9%` | Player win percentage. |
| `%shardcoinflip_wagered%` | `42,500` | Total Shards wagered across all flips. |
| `%shardcoinflip_profit%` | `+11,250` | Net Shard profit or loss. |
| `%shardcoinflip_biggest_win%` | `9,500` | Largest single coinflip win. |
| `%shardcoinflip_streak%` | `4` | Current consecutive win streak. |

---

## `config.yml` Reference

- `coinflip.min-wager` (`50`): Minimum Shards per coinflip.
- `coinflip.max-wager` (`1000000`): Maximum Shards per coinflip.
- `coinflip.max-active-per-player` (`1`): Maximum open listings per player at once.
- `coinflip.tax-percent` (`5.0`): Percentage removed from the total pot (`0.0` disables tax).
- `coinflip.expire-minutes` (`30`): Minutes before an unaccepted bet automatically expires and refunds.
- `coinflip.broadcast-min-pot` (`500`): Minimum combined pot size to announce bets/wins in chat.
- `coinflip.animation.enabled` (`true`) & `steps` (`18`): Controls the live 27-slot decelerating spin GUI watched by both players.
- `gui.border-pane` (`GRAY_STAINED_GLASS_PANE`) & `gui.filler-pane` (`BLACK_STAINED_GLASS_PANE`): Theme panes (automatically mapped on `1.8.8–1.12.2`).
- `discord.enabled` (`false`), `webhook-url`, `server-name`, `min-pot` (`500`), `notify-on-create` (`false`), `notify-on-win` (`true`): Async Discord Webhook embeds showing the player's real Minecraft skin head, wager, payout, and win streak.
