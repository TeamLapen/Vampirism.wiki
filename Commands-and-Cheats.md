# Commands and Cheats
It is obviously not recommend to use these commands during regular gameplay, since they might destroy your experience. Therefore most of them can only be used as an OP or in creative-mode.
But for creating videos or solving problems caused by a bug or testing the alpha versions the following commands might be helpful.   
**There might be more commands, but they are explained on the wiki pages where they are needed**  

## /vampirism \<subcommand\>
#### level \<faction\> \<level\> \[\<player\>\]
Use _/vampirism level vampirism:vampire 10_ to become a vampire of level 10, or _/vampirism level vampirism:hunter 4_ to become a hunter level 4. To become a human just use any faction and level 0.  
You can optionally specify a player for this should be done.
#### levelup \[\<player\>\]
Increase the (faction) level of the player by one. Only works if the player is already part of a faction.
#### glowingEye \<true/false\>
Choose if your vampire eyes should be rendered glowing
#### fang \<type\>
Change your vampire fang type. Type has to be a number >=0.
#### eye \<type\>
Change your vampire eye type. Type has to be a number >=0.
#### currentDimension
Prints the dimension id of the current dimension. Useful if custom sundamage dimensions should be specified in the config
#### bind-action \<slot\> \<action\>
There are two keybindings that can be used to quickly activate actions.  
You can bind a specific action to one of these keys with this command.  
E.g. use _/vampirism bind-action 1 vampirism:bat_ to bind the bat action to the first key.
Use autocomplete to see all available action ids.
#### bloodBar \<empty/fill> [players] or bloodbar set <amount> [players]
Manipulates the bloodbar of given players or yourself.
#### config
With this command you can change some config values without editing the file. Rerun the command to undo a blacklist. Available commands are the following:
> ##### config bloodvalues entity
> Entities can be blacklisted by looking at them while execute the command or searched for in the suggestions. Which means that vampire can no longer get blood from them. (Works for newly spawned entities)

> ##### config sundamage blacklist
> Dimensions and Biomes can be blacklisted for vampire sundamage.

> ##### config sundamage enforce
> Dimensions can be enforced to deliver sundamage to vampires.

### Until Minecraft 1.16
#### checkForVampireBiome
Checks if there is a vampire biome somewhere in the world. Be careful with this since it will pause the server's game loop until it is finished.
_Usage: /vampirism checkForVampireBiome_

## /vampirism-test \<subcommand\>
#### emptyBloodBar  
Empties your blood bar  

# Entity selectors (as of version 1.1)
Vampirism adds a few custom entity selectors, which can be used together with the vanilla ones in commands ("@e[...]").  
**Note: Starting with 1.14 is necessary to use quotes `"` around anything containing `:`**  
Example: `/kill @e["vampirism:faction"="vampirism:vampire"]`

### Faction - 'vampirism:faction'
Select all entities that belong to a given faction. Can be inverted.  
_Example: `/kill @e["vampirism:faction"="vampirism:vampire"]`_  
Kills all vampire players and vampire mobs. 
_Example 2: `/kill @e["vampirism:faction"=!"vampirism:vampire"]`_  
Kills all non vampire players and non vampire mobs.  

### Level - 'vampirism:level'
Selects all players that are on the given level  
_Example: `/kill @a["vampirism:level"=5,"vampirism:faction"="vampirism:vampire"]`_  
Kills all vampire players on level 5.   
For a range of levels use `5..8`  
_Example: `/kill @a["vampirism:level"=5..8,"vampirism:faction"="vampirism:vampire"]`_    

### MinLevel/MaxLevel - 'vampirism:minLevel'/'vampirism:maxLevel' 
**Only 1.12**
Selects all players that are at least on the given level/at max on the given level.  
_Example: `/kill @e["vampirism:minLevel"=7]`_  
Kills all players that are level 7 or higher (vampire and hunter)


