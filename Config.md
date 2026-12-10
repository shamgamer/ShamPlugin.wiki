# Config file information

This page covers **ShamPlugin 26.3.1**. Edit `plugins/ShamPlugin/config.yml` using spaces for indentation, then restart the server to apply your changes. The defaults below are from a fresh install. When upgrading an existing install, keep your custom settings and copy in any new options you want to use. [Default config for 26.3.1](https://github.com/shamgamer/ShamPlugin/blob/v26.3.1/src/main/resources/config.yml)

## General settings

| Setting | Default | What it does |
| --- | --- | --- |
| `config-version` | `3` | Marks the config format. Apply config changes manually when upgrading. |
| `debug` | `false` | Set to `true` for more detail about the Minecraft compatibility check at startup. Run `/sham debug versionsupport` for a detailed check from the console. |

## Discord alerts

ShamPlugin sends console alerts to a Discord text channel through a webhook. Create one in **Server Settings → Integrations → Webhooks**, choose the channel, and copy the webhook URL. Paste the full URL into `webhook-url` in quotes and keep it private. If you are upgrading an old config, replace its `token` and `channel` settings with the webhook URL. [Discord’s webhook setup guide](https://support.discord.com/hc/en-us/articles/228383668-Intro-to-Webhooks)

```yaml
discord alerts:
  enabled: true
  webhook-url: "PASTE_WEBHOOK_URL_HERE"
  ping: "@everyone"
  alert-level: "warn"
  ping-level: "error"
```

| Setting | Default | What it does |
| --- | --- | --- |
| `enabled` | `true` | Turns Discord alerts on or off. |
| `webhook-url` | `""` | The webhook URL for your alerts channel. Alerts remain inactive while it is empty. |
| `ping` | `"@everyone"` | Text added to alerts that meet `ping-level`. Use `@everyone`, `@here`, `<@USER_ID>`, `<@&ROLE_ID>`, or plain text. An empty value falls back to `@everyone`. |
| `alert-level` | `"warn"` | The lowest level sent to Discord. `info` sends info, warnings, and errors. `warn` sends warnings and errors. `error` sends errors only. |
| `ping-level` | `"error"` | The lowest level that includes the configured ping. Use `info`, `warn`, `error`, or `none`. Set it to `"none"` to keep sending alerts without pings. |

Use Discord’s developer mode when you need to copy a user or role ID. [How to find Discord IDs](https://support.discord.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID)

### Alerts ignore list

Add a short piece of text from any alert you want to skip. ShamPlugin drops the whole alert when it finds a match, regardless of capitalization. The default list filters several known Geyser and connection messages. Add your own entries under the same `ignore` list.

```yaml
discord alerts:
  ignore:
    - "Example warning you want to skip"
```

After restarting, run `/sham debug alerts` to send test log messages and check the webhook details. Your alert, ping, and ignore settings also apply to these messages.

## Map

Set the URL that `/map`, `/servermap`, and `/worldmap` show in chat.

```yaml
map:
  enabled: true
  header: "§6Link To The World Map:"
  url: "https://map.example.com"
```

- `enabled` defaults to `true`. Set it to `false` to turn off ShamPlugin’s map command.
- `header` defaults to `"§6Link To The World Map:"`. Use `§` for Minecraft color codes and `""` to show only the link.
- `url` defaults to `"map.changeme.com"`. Replace it with the full URL of your web map. The default shows a setup reminder.

## Uptime

ShamPlugin records when the server is running in `plugins/ShamPlugin/uptime.yml`. Use `/sham uptime` for a summary or `/sham uptime 24h` for the past 24 hours.

| Setting under `uptime` | Default | What it does |
| --- | --- | --- |
| `enabled` | `true` | Enables uptime tracking and `/sham uptime`. |
| `flush-interval-seconds` | `1` | How often the tracker saves running time. |
| `retention-days` | `-1` | How long to keep old uptime records. `-1` keeps them indefinitely. Shorter retention can affect historical totals. |
| `merge-gap-ms` | `1000` | Rolls sessions separated by this many milliseconds or less into one continuous uptime interval. |

## Update checker

ShamPlugin checks Modrinth for a newer build that matches your Minecraft version and the configured loaders. This sends notices about available updates. Install any update yourself. The startup Minecraft compatibility report has its own `debug` setting.

| Setting under `update-checker` | Default | What it does |
| --- | --- | --- |
| `enabled` | `true` | Turns Modrinth update checks on or off. |
| `project-id` | `"w6F3AvdX"` | The Modrinth project to check. Keep this value for ShamPlugin. |
| `loaders` | `["purpur", "paper"]` | The server loaders to look for on Modrinth. |
| `include-prerelease` | `false` | Set to `true` to include pre-releases, such as beta and alpha builds. |
| `interval-hours` | `12` | Hours between checks after the first check, which runs about 10 seconds after startup. Values below `1` use one hour. |
| `notify-console` | `true` | Writes update notices and check failures to the console. |
| `notify-ops` | `true` | Tells online server operators when a check finds an update. |
| `notify-ops-on-login` | `true` | Tells an operator about an update that ShamPlugin has already found when they join. Each operator gets one login notice per available version until the server restarts. |
| `notify-ops-on-login-delay-ticks` | `75` | How long to wait after an operator joins before showing that notice. At 20 ticks per second, `75` ticks is 3.75 seconds. |

## AxRewards login reminder

The `axrewards.login-reminder` section sends a clickable message when a player joins with unclaimed rewards. It requires **AxRewards**, **PlaceholderAPI**, and the `shamplugin.streaks.notify` permission. The permission is allowed by default. For rewards a rank cannot claim, grant a permission such as `shamplugin.streaks.notify.2` to subtract two from that rank’s reminder count. ShamPlugin uses the highest number granted and skips the reminder when the adjusted count is zero.

| Setting | Default | What it does |
| --- | --- | --- |
| `enabled` | `true` | Turns the login reminder on or off. |
| `delay-ticks` | `250` | Waits about 12.5 seconds after login at 20 ticks per second. |
| `placeholder` | `"%axrewards_collectable%"` | Reads the number of unclaimed rewards. The placeholder must return a whole number. |
| `command` | `"/daily"` | The command run when the player clicks it in the reminder. Include the leading slash. |
| `message-single` | Message for one unclaimed reward | The MiniMessage text shown when one reward is available. |
| `message-multiple` | Message for two or more unclaimed rewards | The MiniMessage text shown when more than one reward is available. |
| `sound.enabled` | `true` | Plays a sound with the reminder. |
| `sound.name` | `"entity.experience_orb.pickup"` | The Minecraft sound ID. |
| `sound.volume` | `0.75` | The sound volume. |
| `sound.pitch` | `1.0` | The sound pitch. |

In either message, `<count>` shows the number of available rewards, `<cmd>` adds the clickable command, and `<stk>` shows the current streak. Keep login streaks enabled if you use `<stk>`. For example, `"<gold>You have <count> rewards. Click <cmd> to claim them."`.

## Login streaks

The `axrewards.login-streaks` section controls streaks, missed claims, and the two leaderboards. Player streaks are saved in `plugins/ShamPlugin/streaks.db`.

| Setting | Default | What it does |
| --- | --- | --- |
| `enabled` | `true` | Turns streak tracking, streak commands, and streak rewards on or off. |
| `pause` | `false` | Protects a streak that would expire during a break, such as server maintenance. |
| `claim_period` | `"24h"` | The length of one claim window for calculating missed claims. It is separate from the reward cooldown configured in AxRewards. |
| `default_grace_per_cycle` | `2` | How many missed claim windows a player can cover before losing their streak in one grace cycle. |
| `grace_reset_period` | `"7d"` | How often the grace allowance resets. Changing this can affect active streaks. |
| `grace_reset_day` | `1` | The day used to anchor the reset cycle. `0` is Sunday, `1` is Monday, and `6` is Saturday. |
| `grace_reset_time` | `00:30 UTC` | The time used to anchor the reset cycle. Use quotes, for example `"0:30"` or `"18:30"`, so YAML reads the value as a time string. |
| `leaderboard_update_interval_minutes` | `10` | How long `/streaktop` and `/higheststreaktop` can reuse their last results. Set to `0` to refresh on every request. |
| `leaderboard_display_length` | `10` | How many players to show on each leaderboard, up to 100. |

With the defaults, the grace allowance resets every Monday at 00:30 UTC. Durations support `s`, `m`, `h`, `d`, and `w`, so you can use values such as `"12h"` or `"1d 12h"`. To give a player or rank three graces, grant `shamplugin.graces.3`. If several matching permissions are granted, the highest number wins. LuckPerms lets ShamPlugin read these overrides for offline players.

### Streak rewards

In AxRewards, add `sham streak reward %player% daily` to the console commands for a daily reward. Use `weekly` for a weekly reward or enter the name of a reward type you configured. AxRewards manages when the reward can be claimed. ShamPlugin uses the streak before the claim to choose the highest bonus tier the player qualifies for.

```yaml
axrewards:
  login-streaks:
    rewards:
      daily:
        streak: true
        bonuses:
          3:
            commands:
              - "eco give %player% 5"
          7:
            commands:
              - "eco give %player% 10"
```

- `streak` controls whether the reward counts toward the streak. The default configuration sets `daily.streak` to `true` and `weekly.streak` to `false`.
- Each number under `bonuses` is the minimum streak before the claim. For example, starting with a streak of 6 selects the tier for 3. A qualifying daily claim then brings the streak to 7.
- `commands` are run as the console for the selected tier. ShamPlugin replaces `%player%` with the player’s name. Use commands provided by plugins installed on your server. The `eco` command in the example requires an economy plugin that provides it.
- The shipped daily tiers are 3, 7, 14, and 28. The shipped weekly tiers are 14, 28, and 84. You can change the thresholds and the commands.

## Help menu

`/help` and `/commands` show a list of commands you choose. Players can hover over an entry to see its description. Clicking an entry puts the command in the chat box for the player to edit or send.

| Setting under `help` | Default | What it does |
| --- | --- | --- |
| `enabled` | `true` | Turns ShamPlugin’s help menu on or off. |
| `lines-per-page` | `3` | How many lines of entries to show per page. |
| `max-line-chars` | `45` | The target maximum visible characters per line. |
| `max-per-line` | `5` | How many entries can fit on one line. |
| `force-second-item` | `true` | Fits a second entry onto a line when possible, even if that exceeds `max-line-chars`. |
| `show-help-hint` | `true` | Shows a hint about using the menu and its page controls. |
| `hint-page1-only` | `true` | Limits the configured hint to the first page. |
| `help-hint` | Click and navigation instructions | The hint text. Use `§` for Minecraft color codes. |
| `entries` | Sample server commands | Each entry has a `command` to show and a `description` to display on hover. |

```yaml
help:
  entries:
    - command: "/map"
      description: "Open the world map"
    - command: "/sham uptime"
      description: "Show server uptime statistics"
```

Keep entries for commands your server actually provides. The bundled list includes examples for other plugins.

## Restarter

The `restarter` section is deprecated and still runs in 26.3.1. The bundled schedule is Monday at 19:00 and Friday at 09:00 in the server’s local time zone. Set every day’s list to `[]` if your host or another plugin handles restarts.

| Setting | Default | What it does |
| --- | --- | --- |
| `start-delay-ticks` | `432000` | Waits about six hours after startup at 20 ticks per second before checking the schedule. |
| `interval-ticks` | `10` | Checks the schedule about twice a second at 20 ticks per second. |
| `schedule` | Monday `"19:00"`, Friday `"09:00"` | Each day takes a list of quoted 24-hour times. Use `sunday`, `monday`, `tuesday`, `wednesday`, `thursday`, `friday`, and `saturday` as keys. Use `[]` on each day you want to skip. |
| `warnings` | Warnings from `1h` to `1s` before restart | Set a `message` and `sound` under each warning time you want to use. Supported times are `1h`, `30m`, `10m`, `5m`, `1m`, `30s`, `10s`, `5s`, `4s`, `3s`, `2s`, and `1s`. |
| `restart.command` | `"restart"` | Runs this command as the server console at the scheduled time. Use a command without a leading slash. If dispatch fails, ShamPlugin tries `stop`. |
| `restart.message` | Restart announcement | The message sent to players when the restart starts. |
| `restart.sound` | `"BLOCK_ANVIL_LAND"` | The sound played with the restart announcement. |

Use `&` color codes in restart and warning messages. The bundled config uses Bukkit sound names such as `BLOCK_NOTE_BLOCK_PLING`. Make sure your server or host is set up to start again if the restart command stops it.
