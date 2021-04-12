If you are implementing a web frontend backed by the LibertyBans database, there are a few things which would be helpful to know.

## Requirements

LibertyBans needs to run using MariaDB or MySQL. Local storage options do not work because they only allow connections from the same process.

## Schema Information

### Tables

You may use any database tool of choice to see the tables created.

### Views

if you didn't notice the views, I highly suggest you look at them too. The "simple_" views will help you avoid writing JOINs over and over again. The views are perfect for querying against when you need easily displayable information.

### UUIDs

All UUIDs are stored as BINARY(16). This differs from some other plugins which store UUIDs as text.

For convenience, the `BIN_TO_UUID` SQL function, which is specific to MySQL/MariaDB, will help you convert these BINARY(16) values to CHARs.

### Finding player names for UUIDs

The name history table will help you with that. It is guaranteed that there will be at least one name history entry for every UUID in the database.