
SkyblockX is written in Kotlin, the api can also be used in Java.

See the [Developers](https://github.com/SavageLabs/SkyblockX#developers) section to get the maven/gradle coordinates for the plugin, or compile it yourself and use it locally.

The easiest way to show how to use the plugin is by examples, so here are some:
<br/>
_Examples will all be in Java, if you are using kotlin you should be able to convert this code your self._<br/>
_There will be no imports for the sake of avoiding confusion during code refactors._

**Manipulate/View Configuration Files.**
```java
// View the SkyblockX config options
Config config = Config.INSTANCE;
config.getSkyblockWorldName();

// Set the SkyblockX world biome in config from code.
config.setSkyblockWorldBiome(Biome.BEACH);
// You need to run Config#save to save the option to file.
config.save();
```
**Quests**
```java
// Quests
Quests quests = Quests.INSTANCE;
List<Quest> islandQuests = quests.getIslandQuests();

// Get the first quest's GUI display item.
islandQuests.get(0).getGuiDisplayItem();
```
**Island**
```java
// Get a player's island.
IPlayer player = IPlayerKt.getIPlayer(Bukkit.getPlayer("_ProSavage_"));
Island island = player.getIsland();

// Get Co-Op Islands.
List<Island> coopIslands = player.getCoopIslands();

// Get the island's team.
Set<IPlayer> islandMembers = island.getIslandMembers();

// Get an island from location.
IslandKt.getIslandFromLocation(player.getLocation());
```


