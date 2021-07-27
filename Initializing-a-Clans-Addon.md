```Clans pro offers the ability for its addons to be enabled / disabled on the fly! This means all addon-tied listeners/handlers can be toggled at your own will. Addons DO NOT require a JavaPlugin main class to be loaded.```

```
The construction of an addon is really simple and all registration is handled automatically when found within the "ClansPro/Addons" folder.
```

```JAVA
public class ExampleCycle extends EventCycle {

        // Whether or not to persist in enabling the addon on enable.
	@Override
	public boolean persist() {
		return true;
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

        // Apply any information to be ran when the addon gets picked up here.
	@Override
	public void onLoad() {
		register(new ExampleListener());
	}

        // Apply any information to be ran when the addon gets enabled here.
	@Override
	public void onEnable() {
	
	}

        // Apply any information to be ran when the addon gets disabled here.
	@Override
	public void onDisable() {
	
	}


}
```

```JAVA
// An example listener, go wild. Customize any event you please :)

	public class ExampleListener implements Listener {

		{

			ClanVentBus.subscribeAsync(ChatChannelOtherEvent.class, Vent.Priority.MEDIUM, Plugin, (e, subscription) -> {

				if (e.getChannel().equalsIgnoreCase("my_channel")) {
					e.setDivider(" - ");
					e.setHighlight("Magic");
					e.setPrefix("Muffin");
				}

			});

		}

		@EventHandler
		public void onCustomChat(PlayerJoinEvent e) {

		}

	}
```

```
Now after all this if you have done everything right. In game when checking /ca settings -> Addon Management. You'll see your addon within the list 👍 
```
