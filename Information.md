### Punishments

There are 4 types:
Ban, Mute, Kick, and Warn.

Each punishment may apply to a player or IP address.
* If applied to an IP address, and `strict-ip-checking` is turned ON in config.yml, the punishment will be enforced on each player who has ever used that IP address.
* If applied to an IP address, and `strict-ip-checking` is turned OFF in config.yml, the punishment will only be applied to players whose latest IP address is that IP address.

### Time Formatting
Time formatting follows a simple formula:
`<Number><TimeUnit>`

Available time units:
* m = minutes
* h/hr = hours
* d = days
* mo = months

Examples:
* 3h -> 3 hours
* 8d -> 8 days
* 1mo -> 1 month
* 1m -> 1 minute

### Commands

The basic format for /ban, /mute, and /warn is `/<command> <target> <time> <reason>`

When you ban/mute/warn a player, if you do not specify a time argument, the player will be banned permanently.
E.g.:
* `/ban ExamplePlayer You are banned!` -> ExamplePlayer is banned permanently with reason "You are banned!"
* `/ban ExamplePlayer permanently You are banned!` -> ExamplePlayer is banned permanently with reason "You are banned!"
* `/ban ExamplePlayer 5d You are banned!` -> ExamplePlayer is banned for **five days** with reason "You are banned!"

### Caching

For every player, this plugin stores:
* The player's UUID
* The player's IP addresses, including any addresses they have ever used