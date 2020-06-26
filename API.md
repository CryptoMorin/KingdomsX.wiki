Kingdoms API is one of the things that was reconsidered a lot when it was being coded. It's quite stable and easy to learn.\
Anyone with basic Java knowledge can use the API.\
The API will definitely change if needed without hesitation, so some plugins might break after API updates.

Currently Kingdoms has no maven repo, the best thing to do is to just import the JAR directly.\
Add `Kingdoms` to your `plugin.yml` -> `softdepend`

All the objects have optimized `equals` and `hashCode` method that can be used.

# Basics

#### Getting Kingdom Player

You can get a kingdom player by either using a `Player`, `OfflinePlayer` or `UUID` object.
```java
Player player = ...;
KingdomPlayer kp = KingdomPlayer.getKingdomPlayer(player);
```

#### Getting Kingdoms
You can get a kingdom either by its UUID or name. It's always recommended to use the UUID.\
```java
Kingdom kingdom = Kingdom.getKingdom(name/id);
```

90% of the time you don't even need to get a kingdom this way, most of the kingdom objects have a way to get to the kingdom object. They're all named `getKingdom()`\
Notice that some objects have `getKingdomId()` method, this method is highly recommended instead of `getKingdom()` for performance reasons.\
For example instead of doing `KingdomPlayer#getKingdom().equals(Kingdom)` do `Kingdom#isMember(Player)` or `KingdomPlayer#getKingdomId().equals(kingdomId)`

#### Getting Lands, Structures & Turrets
Kingdoms save locations (other than kingdom and nation home locations) in `SimpleLocation` and `SimpleChunkLocation` objects for memory performance.\
* **SimpleLocation** is the simplified version of `Location`\
* **SimpleChunkLocation** is the simplified version of `Chunk`

These two objects have most of the useful methods (even more) of `Location` and `Chunk`
```java
Player player = ...;
SimpleChunkLocation chunk = new SimpleChunkLocation(player.getLocation());
Land land = chunk.getLand();
// or simply
Land land = Land.getLand(player.getLocation());

Structure structure = land.getStructure();
SimpleLocation = simpLocation = new SimpleLocation(player.getLocation());
Turret turret = land.getTurrets().get(simpLocation);
```

<br>

# Turrets & Structures
Making custom turrets and structures are a little more complicated.
-aaa-a3030333