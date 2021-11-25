
All events in pro utilize the vent system from labyrinth.
Click [here](https://github.com/the-h-team/Labyrinth/wiki/Custom-Events) to learn more.

## Clan Events
```JAVA
        // When a clan is created (pro creation) [Not Cancellable]
	@Subscribe
	public void clanEvent(ClanFreshlyFormedEvent e) {

	}

	// Called when a clan only cooldown expires.
	@Subscribe
	public void clanEvent(ClanCooldownCompleteEvent e) {

	}

	// Called when a clan removes an associate
	@Subscribe
	public void clanEvent(ClanKickAssociateEvent e) {

	}

	// Called when a clan attempts to forcefully remove another clans claim.
	@Subscribe
	public void clanEvent(ClanOverpowerClaimEvent e) {

	}

	// Called any time the clans are re-loaded.
	@Subscribe
	public void clanEvent(ClansLoadingProcedureEvent e) {

	}
```

## Bank Events
```JAVA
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

```

## Claim Events
```JAVA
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

        // Runs 24/7 in the condition that players are online. Refreshes every 1 second. (Light)
        // Modify what happens when the raidshield changes its status
	@Subscribe
	public void clanEvent(RaidShieldEvent e) {

	}

        // Modify what happens when an online player inhabits wilderness
	@Subscribe
	public void clanEvent(WildernessInhabitantEvent e) {

	}

	// Called any time all claims are re-loaded
	@Subscribe
	public void clanEvent(ClaimsLoadingProcedureEvent e) {

	}
```

## Player Events
```JAVA
        // When a clan is in creation (pre creation) [Cancellable]
	@Subscribe
	public void clanEvent(PlayerCreateClanEvent e) {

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
	@Subscribe
	public void clanEvent(AsyncMapDrawEvent e) {

	}

        // Modify the "/c map" formatting.
	@Subscribe
	public void clanEvent(AsyncMapFormatEvent e) {

	}

        // Modify what happens when a user changes chunks
	@EventHandler
	public void clanEvent(ChangeChunkInWorldEvent e) {

	}

	// Called when a player cooldown expires.
	@Subscribe
	public void clanEvent(PlayerCooldownCompleteEvent e) {

	}
```

## Command Events
```JAVA
        // Insert custom information when clan members use sub-command "info" with no target
	@Subscribe
	public void clanEvent(ClanInformationAdaptEvent e) {

	}

        // Insert custom information into the clan command help menu
	@Subscribe
	public void clanEvent(CommandInformationAdaptEvent e) {

	}
```

## Insignia Events
```JAVA
	// Called when a clan insignia is attempting to be built.
	@Subscribe
	public void clanEvent(InsigniaBuildCarrierEvent e) {

	}

	// Called when a players cursor moves over the hitbox of a logo carrier
	@Subscribe
	public void clanEvent(PlayerLookAtCarrierEvent e) {

	}
```

## Associate Events
```JAVA
        // Customize all chat channels.
	@Subscribe
	public void clanEvent(AssociateChatEvent e) {

	}

        // When a clan member attempts updating the clan base modify what happens
	@Subscribe
	public void clanEvent(AssociateUpdateBaseEvent e) {

	}

        // When a clan member attempts leaving the clan modify what happens.
	@Subscribe
	public void clanEvent(AssociateQuitEvent e) {

	}

        // When a clan user attempts claiming land modify what happens
	@Subscribe
	public void clanEvent(AssociateClaimEvent e) {

	}

        // When a clan user attempts un-claiming land modify what happens
	@Subscribe
	public void clanEvent(AssociateUnClaimEvent e) {

	}

        // When a clan user has already claimed land modify what happens.
	@Subscribe
	public void clanEvent(AssociateObtainLandEvent e) {

	}

	// Called when a clan associate is editing their insignia and they're changing colors
	@Subscribe
	public void clanEvent(AssociateChangeBrushColorEvent e) {

	}

	// Called when a clan associate displays either their own or another clans information
	// Alternatively called when a normal (non-associate) player views another clans information.
	@Subscribe
	public void clanEvent(AssociateDisplayInfoEvent e) {

	}

	// Called when a clan associate is either promoted or demoted
	@Subscribe
	public void clanEvent(AssociateRankManagementEvent e) {

	}

	// Called when a clan associate attempts to teleport to somewhere.
	@Subscribe
	public void clanEvent(AssociateTeleportEvent e) {

	}

	// Called when a clan associate successfully attempts to kick another associate from the clan
	@Subscribe
	public void clanEvent(AssociateKickAssociateEvent e) {

	}

	// Called when a clan associate is created from a tamable entity
	@Subscribe
	public void clanEvent(AssociateFromAnimalEvent e) {

	}

	// Called when a clan associate receives a message from a chat channel
	@Subscribe
	public void clanEvent(AssociateMessageReceiveEvent e) {

	}
```

## Vault & Stash Events
```JAVA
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
```

## Kingdom Events
```JAVA
        // Modify what happens when a kingdom completes a quest!
	@Subscribe
	public void clanEvent(KingdomQuestCompleteEvent e) {

	}

        // Modify what happens when a roundtable quest is completed!
	@Subscribe
	public void clanEvent(RoundtableQuestCompleteEvent e) {

	}
```