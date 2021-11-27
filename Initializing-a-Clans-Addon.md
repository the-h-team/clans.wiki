```Clans pro offers the ability for its addons to be enabled / disabled on the fly! This means all addon-tied listeners/handlers can be toggled at your own will. Addons DO NOT require a JavaPlugin main class to be loaded.```

`
The construction of an addon is really simple and all registration is handled automatically when found within the "ClansPro/Addons" folder.
`

```JAVA
public class ExampleAddon extends ClanAddon {

        // Whether or not to persist in enabling the addon on enable.
	@Override
	public boolean isPersistent() {
		return true;
	}

	@Override
	public String getVersion() {
		return "1.0";
	}

	@Override// Spacing in addon names is prohibited.
	public String getName() {
		return "MyAddonName";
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
		getContext().stage(new ExampleListener());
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

		@Subscribe
		public void onChat(AssociateChatEvent e) {
			if (e.getChannel().equals(Channel.valueOf("my-channel"))) {
				e.setMessage("I am a carrot person.");
			}
		}

	}
```

## Register subscriptions/call events
Subscriptions are an alternative to listeners and can be used anywhere for convenience but act the same! 
```JAVA
		//           \/ Pick a priority
		ClanVentBus.LOW_PRIORITY.subscribeTo(() -> AssociateChatEvent.class, (event, subscription) -> {
			// setup subscription.
		}).complete();

		//           \/ Pick a priority
		ClanVentBus.LOW_PRIORITY.subscribeTo(() -> AssociateChatEvent.class, "my_key", (event, subscription) -> {
			// setup subscription.
		}).complete();

		//           \/ Pick a priority
		ClanVentBus.LOW_PRIORITY.unsubscribeFrom(() -> AssociateChatEvent.class, "my_key").complete();

		//                                                       \/ Pick a priority
		Vent.Subscription<ClanEvent> subscription = ClanVentBus.LOW_PRIORITY.retrieve(() -> AssociateChatEvent.class, "my_key");

		ClanVentBus.LOW_PRIORITY.deployFrom(new ClanEvent(false){}, clanEvent -> {
			// modify clan event here before its even called.
		});
```

## **NEWLY Added**
As of 1.3.0 addons can now have dependencies **AND** loadbefore lists.
Does your addon utilize something from another? No problem! Let registration services know with the following:
`Create a dedicated yml file in your addon project's resource folder, this yml has to be called whatever you put in the ClanAddon#getName space and looks like this`
```YAML
dependencies:
  - Addon
loadbefore:
  - AnotherAddon
```

Following this means that there is now a native `getResource` method in the addon abstraction allowing you to pull resources via input stream straight from your addons resource folder like a normal plugin!

`
Now after all this if you have done everything right. In game when checking /ca settings -> Addon Management. You'll see your addon within the list 👍 
`
