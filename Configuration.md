ArimBans' configuration uses YAML. Feel free to use [Online Yaml Parser](https://yaml-online-parser.appspot.com) to validate config files.

**ADUO** = "advanced users only." You should only change an ADUO config section if you know what it does OR if you had a problem and I told you to.

## config.yml

**Storage**
* `mode` - 'mysql' or 'file'. If MySQL is selected, you will have to input your authentication credentials.

  * file *(applicable when using File storage mode)*
    * `url` - ADUO

  * mysql *(applicable when using MySQL storage mode)*
    * `host` - MySQL host, 'localhost' if on the same machine
    * `port` - MySQL port, default 3306
    * `database` - database name
    * `user` - username
    * `password` - password
    * `url` - ADUO
* `min-connections` - internal setting, you can just leave this as default
* `max-connections` - internal setting, you can just leave this as default

**Formatting**
* `use-json` - whether to encode JSON in the json.sk formatting style. A lot of chat-based features will be rendered inoperative if you turn this off.
* `permanent-display` - text to display for permanent punishments
* `console-display` - text to display for the server console
* `date` - date formatting style to use

**Commands**
* `op-protection` - if true, OPs will have no permissions. Otherwise, they have all permissions.
* `detection` - see below
  * `strict-mode` - if on, ArimBans ignores all detection options below and enforces strict checking
  * `ip-listing` - whether to display IP addresses for a player
  * `time-detection` - whether to accept time parameters on all commands

By default, ArimBans will do its job to detect command arguments (`strict-mode` will disable all such detection).

Example 1 - **ip-listing**: If you run `/ipban randomPlayer1 Test`, ArimBans will fetch randomPlayer1's IP addresses and ask you which one to ban. It will NOT ban "randomPlayer1" as if it were an IP address. This is called **ip-listing**. If ip-listing is turned off, you will receive an error message.

Example 2 - **time-detection**: If you run `/ban ProPlayer1 24d Banned for 24 days because I said so!`, ArimBans will act as if you had used `/tempban ProPlayer1 24d Banned for 24 days because I said so!`. This is called **time-detection**. If time-detection is turned off, the ban in this example becomes permanent.

### Everything in config.yml from here on is ADUO ###

**Priorities** - See below
EventPriority values are Bukkit's and BungeeCord's framework for plugins' access to events. If a plugin has a higher priority for an event, it will listen to that event after lesser plugins.
* `bans` - Bukkit/BungeeCord EventPriority
* `mutes` - Bukkit/BungeeCord EventPriority

**Fetchers**

By default, ArimBans will first check the local cache, then query Electroid's API, and finally query the Mojang API. The more fetchers are disabled, the more "player not found" messages you will receive. If the internal and/or ashcon fetchers are disabled, the mojang rate limit will be reached much faster (which is bad!). *It is highly discouraged to disable the ashcon fetcher for BungeeCord, since BungeeCord does not have an internal fetcher!*
* `internal` - whether to use the local cache to query UUIDs/names (Bukkit only)
* `ashcon` - whether to use Electroid's third-party service to query UUIDs/names. [Electroid's API](https://github.com/Electroid/mojang-api) isn't rate-limited.
* `mojang` - whether to use the rate-limited [official Mojang API](https://wiki.vg/Mojang_API).

**Other**
* `config-version:` - DO NOT TOUCH. If you do, your config.yml will reset.
* `plugin-version:` - DO NOT TOUCH. Internal plugin value.

## messages.yml

### Everything from here on is ADUO ###

**Other** - ADUO
* `version:` - DO NOT TOUCH. If you do, your messages.yml will reset.