#### In Biome  
**Name:** `morelootstuff:in_biome`  
**Tags:**  
* `biomes` - An array of biome registry ids as strings.  

**Description:**  
Returns true if the position of the looted object is in one of the specified biomes. If the looted entity is available, its position is used as the position of the looted object. If the looted entity is **not** available but the player is, the player's position is used instead. In the event that neither is available the condition silently returns false.  

To determine what information is available in a given situation, see [[Loot Contexts]]. To learn how to get biome registry ids, see [[Finding Registry IDs]].

***
