#### In Biome  
**Name:** `morelootstuff:in_biome`  
**Tags:**  
* `biomes` - An array of biome registry ids as strings.  

**Description:**  
Returns true if the position of the looted object is in one of the specified biomes. If the looted entity is available, its position is used as the position of the looted object. If the looted entity is **not** available but the player is, the player's position is used instead. In the event that neither is available the condition silently returns false.  

To determine what information is available in a given situation, see [[Loot Contexts]]. To learn how to get biome registry ids, see [[Finding Registry IDs]].

***

#### Has Game Stage  
**Name:** `morelootstuff:has_stage`  
**Requires the [Game Stages API](https://minecraft.curseforge.com/projects/game-stages)**  
**Tags:**  
* `stage` - A stage name

**Description:**  
Returns true if the player has the specified stage. If the player is not available the condition silently returns false.  

To determine what information is available in a given situation, see [[Loot Contexts]].

***

#### Has Any Of Game Stages  
**Name:** `morelootstuff:has_any_of_stages`  
**Requires the [Game Stages API](https://minecraft.curseforge.com/projects/game-stages)**  
**Tags:**  
* `stages` - An array of stage names

**Description:**  
Returns true if the player has any of the specified stages. If the player is not available the condition silently returns false.  

To determine what information is available in a given situation, see [[Loot Contexts]].

***

#### Has All Game Stages  
**Name:** `morelootstuff:has_all_stages`  
**Requires the [Game Stages API](https://minecraft.curseforge.com/projects/game-stages)**  
**Tags:**  
* `stages` - An array of stage names

**Description:**  
Returns true if the player has all of the specified stages. If the player is not available the condition silently returns false.  

To determine what information is available in a given situation, see [[Loot Contexts]].

***
