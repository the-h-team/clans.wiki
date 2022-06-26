
**Most Current Build:**  [![](https://jitpack.io/v/the-h-team/ClansPro.svg)](https://jitpack.io/#the-h-team/ClansPro)

**Importing w/ Maven & Gradel**
```XML
	<repositories>
		<repository>
		    <id>jitpack.io</id>
		    <url>https://jitpack.io</url>
		</repository>
	</repositories>
```
```XML
        <dependency>
	    <groupId>com.github.the-h-team</groupId>
	    <artifactId>ClansPro</artifactId>
	    <version>1.3.9</version>
	</dependency>
```

```GRADLE
	allprojects {
		repositories {
			...
			maven { url 'https://jitpack.io' }
		}
	}
```
```GRADLE
	dependencies {
	        implementation 'com.github.the-h-team:ClansPro:1.3.9'
	}
```

## API access.
All of the information you would need to access for primary api can be found within the `ClansAPI` interface.

Simply use `ClansAPI#getInstance()` to start your modding!
```JAVA
public class Test {

	ClansAPI api = ClansAPI.getInstance();

	public void test(Player p) {

		// Access the user defined associate object. (Same instance)
		ClanAssociate associate = api.getAssociate(p).orElse(null);
		ClanAssociate associate = api.getAssociate(p.getUniqueId()).orElse(null);
		ClanAssociate associate = api.getAssociate(p.getName()).orElse(null);

		// Access a clan multiple ways. (Same instance)
		Clan clan = associate.getClan();
		Clan clan = api.getClanManager().getClan(associate.getClanID());
		Clan clan = api.getClanManager().getClan(p.getUniqueId());
		Clan clan = api.getClanManager().getClan(p).orElse(null);

		// Access a required manager for specific actions.
		ClanManager manager = api.getClanManager();

		ClaimManager manager = api.getClaimManager();

		ShieldManager manager = api.getShieldManager();

	}

}
```

## Structure
Now let's talk about the api structure a little bit and how some of the interfaces connect to eachother.
The easiest way to do this is to start with the base entity `InvasiveEntity` which represents in the clans systems an entity that
has an ability to harbor and control land.

Both a clan object and an associate object (a clan member) are inherently invasive entities. There are natural parsing methods within invasive entities that allow you to know what exact type of invasive entity you're dealing with:
```JAVA
		InvasiveEntity entity = {EntityHere};
		boolean isPlayerAndNotAssociatedToAnything = entity.isPlayer();
		boolean isAnEntityNotAPlayer = entity.isEntity();
		boolean isAValidClanAssociate = entity.isAssociate();
		boolean isTheServerNotAnEntity = entity.isServer();
		boolean isATamableAnimalAssociate = entity.isTamable();

		Clan.Associate a = entity.getAsAssociate();
		OfflinePlayer p = entity.getAsPlayer();
		Entity e = entity.getAsEntity();
		Clan c = entity.getAsClan();
```

Now that you're familiar with base entity parsing, lets work with what's known as an `InvasiveEntity Tag` that describes the very base of the referenced entity. The tag follows less direct checks and will parse anything possible, it contains mirrored checks to that of `InvasiveEntity` for knowing if it belongs to a player, creature entity or other type of entity:
```JAVA
		InvasiveEntity.Tag tag = {TagHere};
		boolean isPlayerAtAll = tag.isPlayer();
		boolean isEntityAndNotPlayer = tag.isEntity();
		boolean isClan = tag.isClan();
		boolean isServer = tag.isServer();
		
		Clan c = tag.getClan();
		Entity entity = tag.getEntity(); // works for online players too.
		Player p = tag.getPlayer();
```

Both a clan associate & a clan are **also** considered to be a `PersistentEntity`.
A `PersistentEntity` is believed to be a type of entity capable of persisting attached data from/to hard storage, you feed it a keyed value and it retains it for a that given entity to be used at any time without prior loading/handling. All this interface does in total is delegate the `MemorySpace` interface from Labyrinth using its `Node` system for data control.

Click [here](https://github.com/the-h-team/Labyrinth/wiki/File-Management) to learn more about the `Node` system.

## Entity types

* `DefaultAssociate` a type of invasive entity belonging to a clan that represents a free willed player.
* `AnimalAssociate` a type of invasive entity belonging to a clan that represents a tamed pet.
* `ServerAssociate` a type of invasive entity belonging to a clan that represents the server itself.
