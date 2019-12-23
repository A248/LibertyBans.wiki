ArimBans' configuration uses YAML. Feel free to use [Online Yaml Parser](https://yaml-online-parser.appspot.com) to validate config files.

# Reloading the config

You can reload the configuration with `/arimbans reload`. You must have the necessary [permissions](https://github.com/A248/ArimBans/wiki/Permissions) to do this.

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

### Everything from here on is ADUO ###

**Other** - ADUO
* `version:` - DO NOT TOUCH. If you do, your messages.yml will reset.