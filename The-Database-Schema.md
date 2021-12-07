If you are implementing a web frontend for the LibertyBans database, or otherwise need to connect to the database schema, some things are helpful to know.

## Requirements

LibertyBans needs to run using MariaDB/MySQL or PostgreSQL. Local storage options (HSQLDB) do not work because they only allow connections from the same process.

## Types

### Binary UUIDs

All UUIDs are stored as BINARY(16). This differs from some other plugins which store UUIDs as text.

* To convert from CHAR to BINARY, use `HEX`:
  * Note that this requires a UUID without dashes.
  * Example: `SELECT HEX('ed5f12cd600745d9a4b9940524ddaecf') FROM DUAL`
* To convert from BINARY to CHAR, use `UNHEX`:
  * The returned string will not have dashes.
  * Example: `SELECT UNHEX(uuid) FROM libertybans_names WHERE name = ?`
* For PostgreSQL, you will need to use `encode` and `decode` instead of `HEX` and `UNHEX`.

### Binary IP Addresses

IP addresses are stored as VARBINARY(16). For an IPv4 address, 4 bytes are used; for IPv6, the entire 16 bytes are used.

On the JVM, you can use `InetAddress.getByAddress(bytes)` to obtain an `InetAddress`.

## Tables

You may use any database tool of choice to see the tables created.

### Columns

Here are some columns for which the meaning may not be entirely clear:
* `victim` and `victim_extra` - The meaning of these columns is dependent on the value of the `victim_type` column. Together, they comprise the data representing a victim. They are either UUIDs or IP addresses.
* `victim_type` - the kind of victim which is punished. Possible values and their meanings:
  * `0` - a UUID. `victim` will be a binary UUID. Corresponds to `VictimType.PLAYER` from the Java API.
  * `1` - an IP address. `victim` will be a binary IP address. Corresponds to `VictimType.ADDRESS` from the Java API.
  * `2` - a composite UUID and IP address combination. `victim` will be a binary UUID and `victim_extra` will be a binary IP address. Corresponds to `VictimType.COMPOSITE` from the Java API.
* `start` - a unix timestamp, in seconds, of when the punishment was created
* `end` - a unix timestamp, in seconds, of when the punishment will end

### Views

if you didn't notice the views, I highly suggest you look at them too. The "simple_" views will help you avoid writing repetitive JOINs.

The views are perfect for when you need easily displayable information.

### Finding player names for UUIDs

Use the `latest_names` view to look up the most recent known name for a UUID.
