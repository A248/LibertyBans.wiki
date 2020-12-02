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

### Javadoc

The javadocs are attached to the artifact and your IDE should be able to download them.

## API Usage

### Getting the instance

The first step to use the API is to get the instance of LibertyBans installed. This should be done once, such as when your plugin starts. Then, when access to the API is required, the instance you previously acquired should be passed.

```java
public class YourClass {

	private final LibertyBans libertyBans = findLibertyBansInstance();
	
	private static LibertyBans findLibertyBansInstance() {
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

Creating punishments starts with a `DraftPunishment`, which is obtained from `PunishmentDrafter`. The draft punishment is sent to LibertyBans, which will add the punishment to the database and return a full `Punishment`.

Building on the previous example, here's what that might look like.

```java
	public void banPlayerUsingLibertyBans(UUID uuidToBan) {

		PunishmentDrafter drafter = libertyBans.getDrafter();

		DraftPunishment draftBan = drafter.draftBuilder().type(PunishmentType.BAN).victim(PlayerVictim.of(uuidToBan))
				.reason("Because I said so").build();

		draftBan.enactPunishment().thenAcceptSync((punishment) -> {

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

### Getting Punishments

There is a comprehensive punishment selection API which allows you to retrieve punishments with certain details. For example, to get all mutes issued nu a specific staff member:

```java
	public ReactionStage<Set<Punishment>> getMutesFrom(UUID staffMemberUuid) {
		PunishmentSelector selector = libertyBans.getSelector();
		
		return selector.selectionBuilder().operator(PlayerOperator.of(staffMemberUuid)).type(PunishmentType.MUTE)
				.build().getAllSpecificPunishments();
	}
```

### Removing Punishments

Assuming you already have a `Punishment` instance, `Punishment#undoPunishment` will remove the punishment easily.

If you don't have a punishment instance on hand, you can use the `PunishmentRevoker`:

```java
	public ReactionStage<?> revokeBanFor(UUID bannedPlayer) {
		PunishmentRevoker revoker = libertyBans.getRevoker();

		// Relies on the fact a single victim can only have 1 active ban
		RevocationOrder revocationOrder = revoker.revokeByTypeAndVictim(PunishmentType.BAN, PlayerVictim.of(bannedPlayer));
		return revocationOrder.undoPunishment().thenAccept((undone) -> {
			if (undone) {
				// ban existed and was undone
			} else {
				// there was no ban
			}
		});
	}
```


### ReactionStage

As you may have noticed, ReactionStage is a subinterface of CompletionStage. It can be converted to a CentralisedFuture, which is a subclass of CompletableFuture, via `toCompletableFuture`. **If you have not used CompletableFuture or CompletionStage before, you will need to understand those classes first.**

ReactionStage/CentralisedFuture is analogous to CompletionStage/CompletableFuture. They're almost exactly the same - ReactionStage/CentralisedFuture extend CompletionStage/CompletableFuture and add a couple more methods.

You can use CompletionStage/CompletableFuture to decouple your plugin from LibertyBans, but you may also want to take advantage of the *Sync* methods on CentralisedFuture.

The sync methods allow you to run callbacks and operations on the main thread similarly how to the *Async* methods run on the common ForkJoinPool. Additionally, CentralisedFuture#join is enhanced to prevent deadlocks should you use `join()`, `get()`, or `get(long, TimeUnit)` while on the main thread. This means that if you have an intermediate operation which depends on the main thread, you can await its completion even if on the main thread itself:

```java
CentralisedFuture<?> future;
future.thenRunSync(() -> { // thenRunSync is not available with CompletableFuture
 // do operation on main thread
}).thenRunAsync(() -> {
 // do async operation
}).join(); // Calling join() will cause a deadlock when using a plain CompletableFuture
```



