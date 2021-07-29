This is no longer valid, all clan based events are now custom vents using labyrinth. Listeners no longer supported.
To be re-done soon.

```JAVA
public class ExampleEventList {

        // Customize clan ally chat channels.
	@EventHandler
	public void clanEvent(ChatChannelAllyEvent e) {

	}

        // Customize clan personal chat channels
	@EventHandler
	public void clanEvent(ChatChannelClanEvent e) {

	}

        // Customize a third-party chat channel
	@EventHandler
	public void clanEvent(ChatChannelOtherEvent e) {

	}

        // Modify what happens on clan claim interactions.
	@EventHandler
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
	@EventHandler
	public void clanEvent(ClaimResidentEvent e) {

	}

        // When a clan member attempts updating the clan base modify what happens
	@EventHandler
	public void clanEvent(ClanBaseUpdateEvent e) {

	}

        // When a clan is created (pro creation) [Not Cancellable]
	@EventHandler
	public void clanEvent(ClanCreatedEvent e) {

	}

        // When a clan is in creation (pre creation) [Cancellable]
	@EventHandler
	public void clanEvent(ClanCreateEvent e) {

	}

        // When a clan member attempts leaving the clan modify what happens.
	@EventHandler
	public void clanEvent(ClanLeaveEvent e) {

	}

        // When a clan user attempts claiming land modify what happens
	@EventHandler
	public void clanEvent(LandPreClaimEvent e) {

	}

        // When a clan user attempts un-claiming land modify what happens
	@EventHandler
	public void clanEvent(LandUnClaimEvent e) {

	}

        // When a clan user has already claimed land modify what happens.
	@EventHandler
	public void clanEvent(LandClaimedEvent e) {

	}

        // Runs 24/7 in the condition that players are online. Refreshes every 1 second. (Light)
        // Modify what happens when the raidshield changes its status
	@EventHandler
	public void clanEvent(RaidShieldEvent e) {

	}

        // Modify what happens when an online player inhabits wilderness
	@EventHandler
	public void clanEvent(WildernessInhabitantEvent e) {

	}

        // Insert custom information when clan members use sub-command "info" with no target
	@EventHandler
	public void clanEvent(ClanInformationAdaptEvent e) {

	}

        // Insert custom information into the clan command help menu
	@EventHandler
	public void clanEvent(CommandHelpInsertEvent e) {

	}

        // Insert your own custom clan sub-commands
	@EventHandler
	public void clanEvent(CommandInsertEvent e) {

	}

        // Insert custom information when clan members use sub-command "info" with a target
	@EventHandler
	public void clanEvent(OtherInformationAdaptEvent e) {

	}

        // Insert custom clan sub-command tab completions
	@EventHandler
	public void clanEvent(TabInsertEvent e) {

	}

        // Modify what happens when a player kills another player regardless of clan vacancy.
	@EventHandler
	public void clanEvent(PlayerKillPlayerEvent e) {

	}

        // Modify what happens when a player punches another player regardless of clan vacancy.
	@EventHandler
	public void clanEvent(PlayerPunchPlayerEvent e) {

	}

        // Modify what happens when a player shoots another player regardless of clan vacancy.
	@EventHandler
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
	@EventHandler
	public void clanEvent(StashInteractEvent e) {

	}

        // Modify what happens when a user opens a clan stash
	@EventHandler
	public void clanEvent(StashOpenEvent e) {

	}

        // Modify what happens when a user interacts with a clan vault
	@EventHandler
	public void clanEvent(VaultInteractEvent e) {

	}

        // Modify what happens when a user opens a clan vault
	@EventHandler
	public void clanEvent(VaultOpenEvent e) {

	}

        // Modify a clan bank creation event
	@EventHandler
	public void clanEvent(AsyncNewBankEvent e) {

	}

        // Modify what happens pre-status within a bank transaction
	@EventHandler
	public void clanEvent(BankPreTransactionEvent e) {

	}

        // Modify what happens within a bank transaction event
	@EventHandler
	public void clanEvent(BankTransactionEvent e) {

	}

        // Modify what happens when a balance is applied within a transaction.
	@EventHandler
	public void clanEvent(BankSetBalanceEvent e) {

	}

}
```