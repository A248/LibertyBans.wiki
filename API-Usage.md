## Adding the dependency ##

### Eclipse ###

Eclipse: Rightclick on Project > Properties > Java Build Path > Libraries > Add external JARs > select ArimBans3_v{VERSION}.jar

### Maven ###

Maven dependency:

```xml
<dependency>
	<groupId>space.arim</groupId>
	<artifactId>bans-api</artifactId>
	<version>{INSERT_LATEST_VERSION}</version>
</dependency>
```

Maven repository:

``` xml
<repository>
  <id>arim-repo</id>
  <url>https://www.arim.space/repo/repository/maven-snapshots/</url>
</repository>
```

## Getting an instance ##

First, you need to retrieve an instance of ArimBansLibrary. You must do this using [UniversalRegistry](https://github.com/A248/UniversalRegistry).

### Example ###

Basic example:
``` java
		ArimBansLibrary arimBans;
		PunishmentPlugin plugin = UniversalRegistry.getRegistration(PunishmentPlugin.class);
		if (plugin instanceof ArimBansLibrary) {
			arimBans = (ArimBansLibrary) plugin;
		} else {
			getLogger().severe("***Could not retrieve ArimBansLibrary*** This plugin requires ArimBans in order to run! Shutting down...");
			getServer().getPluginManager().disablePlugin(this);
			return;
		}
```

Example plugin:
``` java
public class ExamplePlugin extends JavaPlugin implements Listener {

	private ArimBansLibrary arimBans;

	@Override
	public void onEnable() {
		PunishmentPlugin plugin = UniversalRegistry.getRegistration(PunishmentPlugin.class);
		if (plugin instanceof ArimBansLibrary) {
			arimBans = (ArimBansLibrary) plugin;
		} else {
			getLogger().severe("***Could not retrieve ArimBansLibrary*** This plugin requires ArimBans in order to run! Shutting down...");
			getServer().getPluginManager().disablePlugin(this);
			return;
		}
		getLogger().info("Enabled & successfully found ArimBans!");
		
		// now you can do things as normal
	}

	@EventHandler
	public void onJoin(PlayerJoinEvent evt) {
		Player player = evt.getPlayer();
		player.sendMessage("This server uses ArimBans!");
		Subject playerSubject = arimBans.fromUUID(player.getUniqueId());
		if (arimBans.isBanned(playerSubject)) {
			player.sendMessage("What!! You somehow bypassed the punishment plugin! You should be banned!");
		}
	}
}
```

## Elementary usage ##

Check if a player is muted or banned:
``` java
	ArimBansLibrary arimBans = // ... your retrieved instance;
	Player player = // ... some player;
	if (arimBans.isBanned(arimBans.fromUUID(player.getUniqueId()))) {
		player.sendMessage("You are banned! How did you bypass the punishment plugin?");
	} else if (arimBans.isMuted(arimBans.fromUUID(player.getUniqueId()))) {
		player.sendMessage("You are muted!");
	}
```

## Advanced Usage ##

The javadoc may be found [here](https://git.arim.space/javadoc/ArimBans).