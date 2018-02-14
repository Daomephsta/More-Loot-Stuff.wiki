When they generate loot, conditions, functions & loot entries are provided with a random number generator and a loot context. Functions are also provided with the item stack they are acting on. The loot context holds certain information (e.g the killed entity in the case of mob drops), which it makes available to the condition/function/loot entry. Exactly what information a loot context holds depends on the situation. The table below lists all situations in which vanilla generates loot, what information the loot context for that situation holds. It also lists what the looted entity is, if it is available. 

| Situation | Has Luck | Has Looted Entity | Has Player | Has Damage Source |
|---|---|---|---|---|
| Loot Containers (Chests, Hoppers, etc) |&#10003;<sup>1</sup>|&#10007;|&#10003;<sup>1</sup>|&#10007;|
| Mob Drops |&#10003;<sup>2</sup>|&#10003; - the mob killed|&#10003;<sup>2</sup>|&#10003;|
| Minecart Loot |&#10003;<sup>1</sup>|&#10003; - the minecart|&#10003;<sup>1</sup>|&#10007;|
| Fishing |&#10003;|&#10003; - the fishing hook|&#10003;|&#10007;|
| Advancement Loot Rewards |&#10003;|&#10003; - the player|&#10003;|&#10007;|

<sup>1</sup> If loot generation is triggered by a player. This type of loot generation can be triggered by hoppers/pipes inserting or extracting objects, or by anything breaking the loot container, in those cases this information is not available.  
<sup>2</sup> If the entity was hit by a player within the last 60 ticks.