ArimBans' configuration uses YAML. Feel free to use [Online Yaml Parser](https://yaml-online-parser.appspot.com) to validate config files.

**ADUO** = "advanced users only." You should only change an ADUO config section if you know what it does.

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
* `min-connections` - ADUO
* `max-connections` - ADUO

**Formatting**
* `use-json` - whether to encode JSON in the json.sk formatting style. A lot of chat-based features will be rendered inoperative if you turn this off.
* `permanent-display` - text to display for permanent punishments
* `console-display` - text to display for the server console
* `date` - date formatting style to use

**Priorities** - ADUO
* `bans` - internal EventPriority
* `mutes` - internal EventPriority

**Fetchers** - ADUO

By default, ArimBans will first check the local cache, then query Electroid's API, and finally query the Mojang API. The more fetchers are disabled, the more "player not found" messages you will receive. If the internal and/or ashcon fetchers are disabled, the mojang rate limit will be reached much faster (which is bad!). *It is highly discouraged to disable the ashcon fetcher for Bungeecord, since Bungeecord does not have an internal fetcher!*
* `internal` - whether to use the local cache to query UUIDs/names (Bukkit only)
* `ashcon` - whether to use a third-party service to query UUIDs/names. Uses [Electroid's API](https://github.com/Electroid/mojang-api), which isn't rate-limited.
* `mojang` - whether to use the rate-limited [official Mojang API](https://wiki.vg/Mojang_API).

**Other** - ADUO
* `version:` - DO NOT TOUCH. If you do, your config.yml will reset.

## messages.yml


**Other** - ADUO
* `version:` - DO NOT TOUCH. If you do, your messages.yml will reset.