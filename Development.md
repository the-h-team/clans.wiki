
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
	    <version>2.0</version>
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
	        implementation 'com.github.the-h-team:ClansPro:2.0'
	}
```

**Basic clan associate access.**

```JAVA
public class Test {

	ClansAPI api = ClansAPI.getInstance();

	public void test(Player p) {

		ClanAssociate associate = api.getAssociate(p).orElse(null);

		if (associate != null && associate.isValid()) {

			Clan clan = associate.getClan();

			if (clan instanceof DefaultClan) {

				associate.changeNickname("&eBeavis");

				associate.changeBio("This is a description for this user.");

				// Set them to Admin rank.

				associate.setPriority(RankPriority.HIGH);

				DefaultClan defaultClan = (DefaultClan) clan;

				defaultClan.broadcast("&7We are from the default implementation.");

			} else {

				// Choose to type cast for your own clan types.

				clan.broadcast("&3We are a custom implementation.");

			}

			if (clan.getPower() < 0.0) {
				clan.broadcast("&4Well this isn't good...");
				api.getClanManager().delete(clan);
			}


		}
	}

}
```