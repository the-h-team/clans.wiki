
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
	    <version>1.3.0</version>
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
	        implementation 'com.github.the-h-team:ClansPro:1.2.8_R3'
	}
```

**Basic API access.**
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