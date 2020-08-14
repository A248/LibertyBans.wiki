## Dependency Information

The dependency FQDN is:

````
space.arim.libertybans:bans-api:{VERSION}
````

It is available from:

```
https://mvn-repo.arim.space/affero-gpl3/
```

### Maven

With maven, this would be applied as follows:

```xml
<dependencies>
	<dependency>
		<groupId>space.arim.libertybans</groupId>
		<artifactId>bans-api</artifactId>
		<version>{INSERT_LATEST_VERSION}</version>
	</dependency>
	...
</dependencies>

<repositories>
	<repository>
		<id>arim-mvn-agpl3</id>
		<url>https://mvn-repo.arim.space/affero-gpl3/</url>
	</repository>
	...
</repositories>
```

## API Usage

### Getting the instance

The first step to use the API is to get the instance of LibertyBans installed. This should be done once, such as when your plugin starts. Then, when access to the API is required, the instance you previously acquired should be passed.

```java
public class YourClass {

	private final LibertyBans libertyBans;
	
	public YourClass() {
		libertyBans = findLibertyBansInstance();
	}
	
	private LibertyBans findLibertyBansInstance() {
		 Omnibus omnibus = OmnibusProvider.getOmnibus();
		 LibertyBans instance = omnibus.getRegistry().getProvider(LibertyBans.class);
		 if (instance == null) {
			 throw new IllegalStateException("LibertyBans not found");
		 }
		 return instance;
	}
	
}
```

### Adding Punishments

Creating punishments starts with a `DraftPunishment`. The draft punishment is sent to LibertyBans, which will add the punishment to the database and return a full `Punishment`.

Building on the previous example, here's what that might look like.

```java
	public void banPlayerUsingLibertyBans(UUID uuidToBan) {

		Scope scope = libertyBans.getScopeManager().globalScope();
		DraftPunishment draftBan = new DraftPunishment.Builder().type(PunishmentType.BAN).victim(PlayerVictim.of(uuidToBan))
				.operator(ConsoleOperator.INSTANCE).reason("Because I said so").scope(scope).build();

		libertyBans.getEnactor().enactPunishment(draftBan).thenAcceptSync((punishment) -> {

			// In this example it is assumed you have a logger
			// You should not copy and paste examples verbatim
			if (punishment == null) {
				logger.info("UUID {} is already banned", uuidToBan);
				return;
			}
			logger.info("ID of the enacted punishment is {}", punishment.getID());
		});
	}
```
    
