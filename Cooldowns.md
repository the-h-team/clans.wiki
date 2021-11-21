
```JAVA
// Here is an example for the internal Clan Cooldown interface.

// All cooldowns require a clan id for processing. If you don't have one to pass
// you should utilize the HUID object from Labyrinth to create a fake id.

HUID.randomID().toString();
```

```JAVA
public class ExampleCooldown extends ClanCooldown {

	private final String clanId;

        // Assign a clan id to the cooldown.
	public ExampleCooldown(String clanId) {
		this.clanId = clanId;
	}

        // Clan id getter
	@Override
	public String getId() {
		return clanId;
	}

        // Name your cooldown.
	@Override
	public String getAction() {
		return "my-cooldown-name";
	}

        // abp = Absolute Path; Assign a path and allotted time for the cooldown.
	@Override
	public void setCooldown() {
		abp("my-cooldown-name", (int) CooldownLengthInSeconds);
	}

        // Get the cooldown directly from the clan files cache.
	@Override
	public long getCooldown() {
                Node node = ClansAPI.getInstance().getClanManager().getClan(HUID.fromString(clanId)).getNode("cooldown.my-cooldown-name");
		return node.toPrimitive().getLong();
	}

        // Custom your own time format, here is the default one for example using the formatting from the config.
	@Override
	public String fullTimeLeft() {
		return Clan.action.format(Clan.action.format(Clan.action.format(Clan.action.format(ClansAPI.getData().getMessage("cooldown-active"), "%d", String.valueOf(getDaysLeft())), "%h", String.valueOf(getHoursLeft())), "%m", String.valueOf(getMinutesLeft())), "%s", String.valueOf(getSecondsLeft()));
	}

	@Override // Now an optional thing, provide another cooldown reference to this cooldown.
	public ClanCooldown getAttachment() {
		return this;
	}
}
```





---









```Here you will see an example of how once you've created the object you would use it.```

```JAVA
public ClanCooldown getCooldown(Clan c) {
		return c.getCooldown("my-cooldown-name") != null ? c.getCooldown("my-cooldown-name") : CompletableFuture.supplyAsync(() -> {
		ExampleCooldown cooldown = new ExampleCooldown(c.getClanId().toString());
                cooldown.save();
		return cooldown;
	}).join();
}
```

```JAVA
// Alternatively if you store the id of the object yourself you can use this method to get the cooldown.

ClanCooldown.getById("my-cooldown-id");

```

```JAVA
// If you wish to delete a cooldown from cache use

// NOTE: If you are using a valid clan Id for a cooldown object it will automatically delete itself from cache when complete.

ClanCooldown.remove(ClanCooldown c);

```


```JAVA
// Check our precondition for the cooldown checks.
Message msg = new Message(Player p);
Clan c = ClansAPI.getInstance().getClan((Player).getUniqueId());
if (precondition met) {
	if (getCooldown(c).isComplete()) {
		// do my stuff & reset the time on the cooldown.

		getCooldown(c).setCooldown();
	} else {
                // Send the user the full time format from our custom object.
		msg.send(getCooldown(c).fullTimeLeft());
		return true;
	}
}

```

