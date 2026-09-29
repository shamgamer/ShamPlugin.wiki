# Commands (v26.3.0)
Every ShamPlugin command, its arguments, permission node, and what it does.

> ## Legend
> `[ ]` optional argument · `< >` required argument · `|` one of several choices · *(default)* = the node's default value in `plugin.yml`.

## Quick Reference

| Command | What it does | Permission (default) |
|---|---|---|
| `/help [page]` | Shows the configured command list with hover + click-to-fill. Alias: `/commands`. | `shamplugin.help` *(true)* |
| `/map` | Sends the server's world-map link. Aliases: `/servermap`, `/worldmap`. | `shamplugin.map` *(true)* |
| `/streak` | Shows **your** login streak status. | `shamplugin.streak` *(true)* |
| `/streaktop` | Leaderboard of the highest **current/active** streaks. | `shamplugin.streak` *(true)* |
| `/higheststreaktop` | Leaderboard of the **all-time highest** streaks. | `shamplugin.streak` *(true)* |
| `/sham uptime [period]` | Shows server uptime statistics for a period (or all at once). | `shamplugin.uptime` *(true)* |
| `/sham streak` | Same as `/streak` — your own status. | `shamplugin.streak` *(true)* |
| `/sham streak get <player>` | Shows another player's streak status. | `shamplugin.streak.get.others` *(op)* |
| `/sham streak set <player> <value> [true\|false]` | Sets a player's streak to `<value>`. **Admin.** | `shamplugin.admin` *(op)* |
| `/sham streak reward <player> <type>` | Grants the configured streak reward for `<type>`. **Admin** — meant to be run by AxRewards. | `shamplugin.admin` *(op)* |
| `/sham debug alerts` | Tests Discord webhook alerts and shows alert/webhook info. **Debug.** | `shamplugin.debug` *(op)* |
| `/sham debug versionsupport` | Runs the version-support compatibility check (details to console). **Debug.** | `shamplugin.debug` *(op)* |
| `/version shamplugin` | Built-in server command — shows ShamPlugin's info from `plugin.yml`. Aliases: `/ver`, `/about`. | `bukkit.command.version` *(true)* |

The root command `/sham` with no arguments prints a usage list filtered to what you're allowed to run. All subcommands support tab completion.

---

## Player Commands
todo - more in depth for each command and command categories.

## Permissions Reference
| Node | Default | Grants access to |
|---|---|---|
| `shamplugin.map` | true | `/map` |
| `shamplugin.help` | true | `/help` |
| `shamplugin.streak` | true | `/streak`, `/sham streak`, `/streaktop`, `/higheststreaktop` |
| `shamplugin.uptime` | true | `/sham uptime` |
| `shamplugin.streak.get.others` | op | `/sham streak get <player>` |
| `shamplugin.debug` | op | `/sham debug …` |
| `shamplugin.admin` | op | `/sham streak set`, `/sham streak reward` (and bundles the nodes above) |

For the full plugin permissions check the [permissions wiki page](https://github.com/shamgamer/ShamPlugin/wiki/Permissions#current-permissions).