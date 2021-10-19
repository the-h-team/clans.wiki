
All events in pro utilize the vent system from labyrinth.
Click [here](https://github.com/the-h-team/Labyrinth/wiki/Custom-Events) to learn more.

```JAVA
public class ExampleEventList {

        // Customize all chat channels.
	@Subscribe
	public void clanEvent(ClanChatEvent e) {

	}

        // Modify what happens on clan claim interactions.
	@Subscribe
	public void clanEvent(ClaimInteractEvent e) {
		switch (e.getType()) {
			case BUILD:
				break;
			case BREAK:
				break;
			case USE:
				break;
		}
	}

        // When an online player inhabits a clan claim modify what happens
	@Subscribe
	public void clanEvent(ClaimResidentEvent e) {

	}

        // When a clan member attempts updating the clan base modify what happens
	@Subscribe
	public void clanEvent(ClanBaseUpdateEvent e) {

	}

        // When a clan is created (pro creation) [Not Cancellable]
	@Subscribe
	public void clanEvent(ClanCreatedEvent e) {

	}

        // When a clan is in creation (pre creation) [Cancellable]
	@Subscribe
	public void clanEvent(ClanCreateEvent e) {

	}

        // When a clan member attempts leaving the clan modify what happens.
	@Subscribe
	public void clanEvent(ClanLeaveEvent e) {

	}

        // When a clan user attempts claiming land modify what happens
	@Subscribe
	public void clanEvent(LandPreClaimEvent e) {

	}

        // When a clan user attempts un-claiming land modify what happens
	@Subscribe
	public void clanEvent(LandUnClaimEvent e) {

	}

        // When a clan user has already claimed land modify what happens.
	@Subscribe
	public void clanEvent(LandClaimedEvent e) {

	}

        // Runs 24/7 in the condition that players are online. Refreshes every 1 second. (Light)
        // Modify what happens when the raidshield changes its status
	@Subscribe
	public void clanEvent(RaidShieldEvent e) {

	}

        // Modify what happens when an online player inhabits wilderness
	@Subscribe
	public void clanEvent(WildernessInhabitantEvent e) {

	}

        // Insert custom information when clan members use sub-command "info" with no target
	@Subscribe
	public void clanEvent(ClanInformationAdaptEvent e) {

	}

        // Insert custom information into the clan command help menu
	@Subscribe
	public void clanEvent(CommandHelpInsertEvent e) {

	}

        // Insert your own custom clan sub-commands
	@Subscribe
	public void clanEvent(CommandInsertEvent e) {

	}

        // Insert custom information when clan members use sub-command "info" with a target
	@Subscribe
	public void clanEvent(OtherInformationAdaptEvent e) {

	}

        // Insert custom clan sub-command tab completions
	@Subscribe
	public void clanEvent(TabInsertEvent e) {

	}

        // Modify what happens when a player kills another player regardless of clan vacancy.
	@Subscribe
	public void clanEvent(PlayerKillPlayerEvent e) {

	}

        // Modify what happens when a player punches another player regardless of clan vacancy.
	@Subscribe
	public void clanEvent(PlayerPunchPlayerEvent e) {

	}

        // Modify what happens when a player shoots another player regardless of clan vacancy.
	@Subscribe
	public void clanEvent(PlayerShootPlayerEvent e) {

	}

        // Modify what happens what the "/c map" map get's drawn
	@EventHandler
	public void clanEvent(AsyncMapDrawEvent e) {

	}

        // Modify the "/c map" formatting.
	@EventHandler
	public void clanEvent(AsyncMapFormatEvent e) {

	}

        // Modify what happens when a user changes chunks
	@EventHandler
	public void clanEvent(ChangeChunkInWorldEvent e) {

	}

        // Modify what happens when a user interacts with a clan stash
	@Subscribe
	public void clanEvent(StashInteractEvent e) {

	}

        // Modify what happens when a user opens a clan stash
	@Subscribe
	public void clanEvent(StashOpenEvent e) {

	}

        // Modify what happens when a user interacts with a clan vault
	@Subscribe
	public void clanEvent(VaultInteractEvent e) {

	}

        // Modify what happens when a user opens a clan vault
	@Subscribe
	public void clanEvent(VaultOpenEvent e) {

	}

        // Modify a clan bank creation event
	@Subscribe
	public void clanEvent(AsyncNewBankEvent e) {

	}

        // Modify what happens pre-status within a bank transaction
	@Subscribe
	public void clanEvent(BankPreTransactionEvent e) {

	}

        // Modify what happens within a bank transaction event
	@Subscribe
	public void clanEvent(BankTransactionEvent e) {

	}

        // Modify what happens when a balance is applied within a transaction.
	@Subscribe
	public void clanEvent(BankSetBalanceEvent e) {

	}

}
```