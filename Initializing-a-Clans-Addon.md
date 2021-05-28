```Clans pro offers the ability for its addons to be enabled / disabled on the fly! This means all addon-tied listeners/handlers can be toggled at your own will. Addons DO NOT require a JavaPlugin main class to be loaded.```

```
The construction of an addon is really simple and all registration is handled automatically when found within the "ClansPro/Addons" folder.
```

```JAVA
public class ExampleCycle extends EventCycle {

	private final List<Listener> additions = new LinkedList<>();

        // Whether or not to persist in enabling the addon on enable.
	@Override
	public boolean persist() {
		return true;
	}

	@Override
	public EventCycle getInstance() {
		return this;
	}

	@Override
	public String getVersion() {
		return "1.0";
	}

	@Override
	public String getName() {
		return "My Addon Name";
	}

	@Override
	public String getDescription() {
		return "My addon description.";
	}

	@Override
	public String[] getAuthors() {
		return new String[]{"Potato"};
	}

	@Override
	public Collection<Listener> getAdditions() {
		return additions;
	}

        // Apply any information to be ran when the addon gets picked up here.
	@Override
	public void onLoad() {
		additions.add(new ExampleListener());
	}

        // Apply any information to be ran when the addon gets disabled here.
	@Override
	public void onDisable() {
		additions.add(new ExampleListener());
	}


}
```

```JAVA
// An example listener, go wild. Customize any event you please :)

public class ExampleListener implements Listener {

	@EventHandler
	public void onCustomChat(ChatChannelOtherEvent e) {
		if (e.getChannel().equalsIgnoreCase("MYCUSTOM")) {
			e.setDivider(" - ");
			e.setPrefix("This is ");
			e.setHighlight("Magic");
		}
	}

}
```

```
Now after all this if you have done everything right. In game when checking /ca settings -> Addon Management. You'll see your addon within the list 👍 
```
