### Filling out clan blueprints
```Here we fill out a blueprint object that will construct a fresh clan for us```
```JAVA
	public void buildClan(Player leader) {
		UUID fakeTarget = UUID.randomUUID();
                // Passing a clan name and boolean into the constructor. The boolean tells us if the clan will be locked or not on creation.
		ClanBuilder blueprint = new ClanBlueprint("Wilson",
				false).
				setLeader(leader).
				setPassword("cake").
                                // RankPriority's are in order {NORMAL: 0, HIGH: 1, HIGHER: 2, HIGHEST: 3}
				addMember(fakeTarget, RankPriority.HIGHER).toBuilder();
                // Crucial step towards being able to properly set values to the clan, supplying the clan from the initial blueprints.
		blueprint.supply();
                // Sets both friendly fire true and pvp mode to war
		blueprint.setIsFriendly(false);
                // Simply gives them clan power.
		blueprint.givePower(2.5);
                // Give them extra max claims.
		blueprint.giveClaims(2);
	}
```