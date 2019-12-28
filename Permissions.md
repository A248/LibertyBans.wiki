### Bans ###

* `arimbans.ban.do` - required for banning
* `arimbans.ban.undo` - required for unbanning
* `arimbans.ban.use` - ban _players_
* `arimbans.ban.ip` - ban _IPs_
* `arimbans.ban.exempt` - if players have this permission*, they cannot be banned except by players who have the next permission
* `arimbans.ban.exempt.bypass` - ability to bypass ban exemption
* `arimbans.ban.dur.<timespan>` - permission to ban players for an amount of time.
  * Use _arimbans.ban.dur.perm_ for permanent duration.
  * The timespan follows the same format as for commands. Thus `arimbans.ban.dur.6d` grants permission to ban for six days at most.
  * If a player has multiple duration permissions, the longest duration is used.
* `arimbans.ban.notify` - receive notifications for bans and unbans

*Some permissions plugins do not support offline player permission checks.

### Mutes ###

Mute permissions are similar to ban permissions, except that they start with `arimbans.mute` instead.

### Warn ###

Warn permissions are similar to ban permissions, except that they start with `arimbans.warn` instead.

### Kicks ###

Kick permissions are similar to ban permissions, except that they start with `arimbans.kick` instead. Also, there are no duration permissions for kicks.

### Everything Else ###

These should be all self-explanatory:
* `arimbans.banlist`
* `arimbans.mutelist`
* `arimbans.history`
* `arimbans.warns`
* `arimbans.status`
* `arimbans.iplookup`
* `arimbans.geoip`
* `arimbans.alts`
* `arimbans.blame`
* `arimbans.rollback`
* `arimbans.editreason`