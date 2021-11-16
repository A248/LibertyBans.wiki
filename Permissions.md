### Any Command ###

As a pre-requisite for any command, you must have the permission:

`libertybans.commands`

### Bans ###

* `libertybans.ban.command` - required as a prerequisite for banning
* `libertybans.ban.ip` - required for banning _IPs_
* `libertybans.ban.undo` - required as a prerequisite for unbanning
* `libertybans.ban.undoip` - required for unbanning _IPs_
* `libertybans.ban.silent` - use the silent feature for bans (e.g. `ban -s`)
* `libertybans.ban.silentundo` - use the silent feature for unbans (e.g. `unban -s`)
* `libertybans.ban.notify` - receive notifications for bans
* `libertybans.ban.unnotify` - receive notifications for unbans
* `libertybans.ban.notifysilent` - receive notifications for all bans, even those executed with "-s"
* `libertybans.ban.unnotifysilent` - receive notifications for all unbans, even those executed with "-s"

* *If duration permissions are enabled:* `libertybans.ban.dur.<timespan>` is needed to ban players for an amount of time.
  * Use _libertybans.ban.dur.perm_ for permanent duration.
  * The timespan follows the same format as for commands. `libertybans.ban.dur.6d` grants permission to ban for six days at most.
  * If a player has multiple duration permissions, the longest duration is used.
  * Note: On LibertyBans 0.7.6 and earlier, a bug existed which changed the duration permission format to `libertybans.dur.ban.<timespan>` ('dur' and 'ban' are swapped). This permission format is still supported for compatibility reasons. It will be removed in 1.0.0.

A player must have all the relevant permissions in order to execute or undo a ban. Some examples:
* `/ban A248 30d You are banned` requires the permissions libertybans.ban.command. If duration permissions are enabled, libertybans.ban.dur.30d or a longer duration permission is also required.
* `/ipban A248 You are banned` requires the permissions libertybans.ban.command and libertybans.ban.ip. If duration permissions are enabled, libertybans.ban.dur.perm is required.

### Mutes ###

Mute permissions are similar to ban permissions, except that they start with `libertybans.mute` instead.

### Warn ###

Warn permissions are similar to ban permissions, except that they start with `libertybans.warn` instead.

### Kicks ###

Kick permissions are similar to ban permissions, except that they start with `libertybans.kick` instead. Also, there are no duration permissions for kicks.

## Lists

* `libertybans.list.banlist` - /banlist
* `libertybans.list.mutelist` - /mutelist
* `libertybans.list.history` - /history
* `libertybans.list.warns` - /warns
* `libertybans.list.blame` - /blame

## Alt Management

* `libertybans.alts.command` - /alts command
* `libertybans.alts.autoshow` - see a report when a player joins on a detected alt account
* `libertybans.alts.accounthistory.list` - /accounthistory list
* `libertybans.alts.accounthistory.delete` - /accounthistory delete

## Everything Else

* `libertybans.admin.reload` - /libertybans reload
* `libertybans.admin.restart` - /libertybans restart
* `libertybans.admin.debug` - /libertybans debug
* `libertybans.admin.import` - /libertybans import