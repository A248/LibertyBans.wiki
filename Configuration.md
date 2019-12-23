ArimBans' configuration uses YAML. Feel free to use [Online Yaml Parser](https://yaml-online-parser.appspot.com) to validate config files.

### Reloading the config

You can reload most of the configuration with `/arimbans reload`. You must have the necessary [permissions](https://github.com/A248/ArimBans/wiki/Permissions) to do this.

Some configuration sections cannot be reloaded by command. For the storage settings, you must restart the server.

## config.yml

**Storage**
* `mode` - 'mysql' or 'file'. If MySQL is selected, you will have to input your authentication credentials.
* `table-prefix` - optional

* file - *(applicable when using File storage mode)*
  * `url` - don't touch this unless you know what you are doing

* mysql - *(only applicable when using MySQL storage mode)*
  * `host` - MySQL host, 'localhost' if on the same machine
  * `port` - MySQL port, default 3306
  * `database` - database name
  * `user` - username
  * `password` - password
  * `url` - don't touch this unless you know what you are doing

* `restart-on-reload` - experimental option, default false (off). If turned on

**Formatting**
* `use-json` - whether to encode JSON in the json.sk formatting style. A lot of chat-based features will be rendered inoperative if you turn this off.
* `permanent-arguments` - if a staff member specifies these as a time-argument, it is understood to mean a permanent duration. E.g., this bans ExamplePlayer permanently */ban player1 permanent You are banned permanently*.
* `permanent-display` - text to display for permanent punishments
* `console-display` - text to display for the server console
* `date` - date formatting style to use. dd -> days, MM -> months, yyyy -> years, HH -> hours, mm-> minutes, ss -> seconds.

**Commands**
* `op-protection` - if true, OPs will have no permissions. Otherwise, they have all permissions.
* `reasons`
  * `permit-blank` - whether to allow admins to specify blank reasons.
  * `default-reason` - if `permit-blank` is turned on and a blank reason is specified, `default-reason` will be displayed as the reason.
* `confirm-unpunish`
  * `unbans` - if true, ArimBans will ask you for confirmation when unbanning players. E.g., you will receive a message "Are you sure you want to...? Click here if yes"
  * `unmutes` - if true, ArimBans will ask you for confirmation when unmuting players
  * `unwarns` - if true, ArimBans will ask you for confirmation when unwarning players
* `rollback-detail` - optional setting. If false, the rollback command will be less verbose.
* `block for muted` - a list of commands muted players cannot use

### Everything in config.yml from here on is optional ###

**Priorities** - See below
EventPriority values are Bukkit's and BungeeCord's framework for plugins' access to events. If a plugin has a higher priority for an event, it will listen to that event after lesser plugins.
* `bans` - Bukkit/BungeeCord EventPriority
* `mutes` - Bukkit/BungeeCord EventPriority

**Fetchers**

* `uuids` - which UUID API sites to query
  By default, ArimBans will first check the local cache, then query Electroid's API, and finally query the Mojang API. The more fetchers are disabled, the more "player not found" messages you will receive. If the internal and/or ashcon fetchers are disabled, the mojang rate limit will be reached much faster (which is bad!). *It is highly discouraged to disable the ashcon fetcher for BungeeCord, since BungeeCord does not have an internal fetcher!*
  * `internal` - whether to use the local cache to query UUIDs/names (Bukkit only)
  * `ashcon` - whether to use [Electroid's API](https://github.com/Electroid/mojang-api), which isn't rate-limited.
  * `mojang` - whether to use the rate-limited [official Mojang API](https://wiki.vg/Mojang_API).
* `ips` - which geo-ip-checking sites to query
  * `ipStack`
    * `enable` - if you want to use ipstack, you must signup at [ipstack.com](https://ipstack.com)
    * `key` - ipstack requires a key. See their website for details.
  * `freeGeoIp` - enable [freegeoip.app](https://freegeoip.app)
  * `ipApi` - enable [ipapi.co](https://ipapi.co)

**Logs**
* `log-to-console-threshold` - integer threshold at which logs to the internal plugin log are sent to the main server console. The lower the value, the more messages in server console. All messages, regardless, are in /plugins/ArimBans/logs/.
* `log-directory-keep-alive` - how long, in days, to preserve old log directories before automatically deleting them.

**Other**
* `do-not-touch-version:` - DO NOT TOUCH. If you do, your config.yml will reset.

## messages.yml

The messages.yml file should be mostly self-explanatory. However, if you are unsure, refer here for information.

* `all` - these settings apply to all/most commands
  * `prefix`
    * `enable` - whether to prefix all messages
    * `value` - the prefix itself
  * `base-permission-message` - permission denied message for the main command, `/arimbans`
  * `invalid`
    * `uuid` - if the argument specified is not a valid playername or player UUID.
    * `ip` - if the argument specified is not a valid IP.
    * `both` - if the argument specified is neither a valid IP nor playername nor UUID.
  * `ip-selector` - some commands support the ip selector feature. If you specify a player but the command requires an IP address, you will be provided with all the IPs of the specified player and asked to choose.
    * `message` - the message itself
    * `element` - a part of the message. This will be put together and become the `%LIST%` variable in the `message`
  * `usage` - usage message for the main command, `/arimbans`

**Additions** *(applies to adding punishments)*
* `bans`
  * `usage` - usage message
  * `permission`
    * `command` - permission message for /ban
    * `no-ip` - permission message for ip-banning
    * `time` - permission message for time permissions
    * `dur-perms` - see the [permissions page](https://github.com/A248/ArimBans/wiki/Permissions) for further information on duration-based permissions.
  * `error`
    * `conflicting` - if there is a conflicting punishment. A player cannot be banned twice at the same time.
    * `exempt` - if the target player is exempt from bans. See the [permissions page](https://github.com/A248/ArimBans/wiki/Permissions) for further information on exemptions.
  * `successful`
    * `message` - the message to display on successful punishment
    * `notification` - the notification to send to all staff members with applicable permissions
  * `layout` - what the banned player will see when kicked/disconnected from the server
* `mutes` - similar to bans, but for mutes
* `warns` - similar to bans, but for warns. There is no conflicting error message because a player can have multiple active mutes.
* `kicks` - similar to bans, but for kicks. There are some sections which are different because kicks cannot be applied to online players.

**Removals**
* `bans`
  * `usage` - usage message
  * `permission`
    * `command` - permission message for /unban
    * `no-ip` - permission for unbanning IPs
  * `error`
    * `not-found` - if the ban was not found
    * `confirm` - confirmation message sent if configured in config.yml settings
  * `successful`

**WIP**

**Other** - ADUO
* `version:` - DO NOT TOUCH. If you do, your messages.yml will reset.