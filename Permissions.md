This page includes the plugin.yml permission segment of the plugin for diffrent versions.

for a more in depth and readable breakdown of the permissions relating to commands check this page: [Commands-Permission-Refrence](https://github.com/shamgamer/ShamPlugin/wiki/Commands#permissions-reference) | [Commands](https://github.com/shamgamer/ShamPlugin/wiki/Commands)

> this entire page needs to be reworked.

# Current Permissions
## Version 26.3.0
```
permissions:

  shamplugin.map:
    description: Allows usage of /map command
    default: true

  shamplugin.help:
    description: Allows usage of /help command
    default: true

  shamplugin.uptime:
    description: Allows usage of /sham uptime command
    default: true

  shamplugin.streaks.notify:
    description: Allows login reward reminder messages. Set this node false to disable reminders, even when a numeric override is granted.
    default: true

  shamplugin.streaks.notify.<number>:
    description: Adjusts the reminder count (count - <number>); requires shamplugin.streaks.notify.
    default: false

  shamplugin.streak:
    description: Allows usage of /streak, /sham streak, /streaktop and /higheststreaktop
    default: true

  shamplugin.graces:
    description: Base node for login streak grace overrides. Use shamplugin.graces.<number> to set a player's grace count.
    default: false

  shamplugin.graces.<number>:
    description: Replace <number> with the grace amount, for example shamplugin.graces.3.
    default: false

  shamplugin.streak.get.others:
    description: Access for /sham streak get <name>
    default: op

  shamplugin.debug:
    description: Access for /sham debug commands set
    default: op

  shamplugin.admin:
    description: Admin commands
    default: op
    children:
      shamplugin.streak: true
      shamplugin.streak.get.others: true
      shamplugin.uptime: true
      shamplugin.debug: true
```

# Older and Legacy Versions
### TODO, missing inbetween versions.
## Version 2.8.0
```
permissions:
  kakchuplugin.map:
    description: Allows usage of /map command
    default: true
  kakchuplugin.help:
    description: Allows usage of /help command
  kakchuplugin.uptime:
    description: Allows usage of /uptime command
    default: true
  kakchuplugin.loginrewards:
    description: Allows login reward reminder message
    default: true
```
* Old kakchuplugin.kakchuversion was moved into /version kakchu
## Versions 2.6.0 to 2.7.1
```
permissions:
  kakchuplugin.map:
    description: Allows usage of /map command
    default: true
  kakchuplugin.help:
    description: Allows usage of /help command
  kakchuplugin.uptime:
    description: Allows usage of /uptime command
    default: true
```
## Version 2.5.5
```
permissions:
  kakchuplugin.map:
    description: Allows usage of /map command
    default: true
  kakchuplugin.help:
    description: Allows usage of /help command
    default: true
  kakchuplugin.kakchuversion:
    description: Allows usage of /kakchuversion command
    default: true
  kakchuplugin.uptime:
    description: Allows usage of /uptime command
    default: true
```
## For Version 2.5.4
```
permissions:
  kakchuplugin.map:
    description: Allows usage of /map command
    default: true
  kakchuplugin.help:
    description: Allows usage of /help command
    default: true
  kakchuplugin.kakchuversion:
    description: Allows usage of /kakchuversion command
    default: true
  kakchuplugin.uptime:
    description: Allows usage of /uptime command
    default: true
  kakchuplugin.kakchuchangelog:
    description: Allows usage of /kakchuchangelog command
    default: true
```