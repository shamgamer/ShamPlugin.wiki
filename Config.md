Config file information
## Alerts Bot Token
(Default) `token: ""`

The bot token for your bot that will handle the alerts. it must be in the server and have access to the channel you want it to use. [discord apps dev portal](https://discord.com/developers/applications)
## Alerts Channel ID
(Default) `channel: ""`

The discord channel ID for the text channel that the bot will send the alerts to. must be inside the "" (channel: "ChannelId"). [How to find channel id](https://support.discord.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID#h_01HRSTXPS5FMK2A5SMVSX4JW4E)
## Alerts Ping
(Default) `ping: "@everyone"`
If empty it will ping @everyone, pings can be @everyone, @here, <@USER_ID>, <@ROLE_ID>. [how to find id's](https://support.discord.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID)
## Alerts Ignore
```
  ignore:
    - "Example text for something that the alert will ignore"
    - "If something that the alert will ping about contains this it will not alert about it"
```
Every time an error or warn is sent in console it will check to see if it contains the string from the list. if it does the alert message will be dropped.
## Map URL
```
links:
  map-url: "https://YourMapWebsiteLink.com"
```
When a uses /map. what link will be displayed in chat.