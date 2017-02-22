# Commands and Cheats
It is obviously not recommend to use these commands during regular gameplay, since they might destroy your experience. Therefore most of them can only be used as an OP or in creative-mode.
But for creating videos or solving problems caused by a bug or testing the alpha versions the following commands might be helpful.   
**There are more commands, but they are explained on the wiki pages where they are needed**  

## /vampirism <subcommand>
#### checkForVampireBiome
Checks if there is a vampire biome somewhere in the world. Be careful with this since it will pause the server's game loop until it is finished.
_Usage: /vampirism checkForVampireBiome_
#### <level>
Use _/vampirism level Vampire 10_ to become a vampire of level 10. or _/vampirism level Hunter 4_ to become a hunter level 4.
#### help
Show all subcommands

## /vampirism-test <subcommand>
#### emptyBloodBar  
Empties your blood bar  
#### help
Show all subcommands

# Entity selectors (as of version 1.1)
Vampirism adds a few custom entity selectors, which can be used together with the vanilla ones in commands ("@e[...]").

### Faction - 'vampirism:faction'
Select all entities that belong to a given faction. Can be inverted.  
_Example: "/kill @e[vampirism:faction=vampire]"_  
Kills all vampire players and vampire mobs. 
_Example 2: "/kill @e[vampirism:faction=!vampire]"_  
Kills all non vampire players and non vampire mobs.  

### Level - 'vampirism:level'
Selects all players that are on the given level  
_Example: "/kill @a[vampirism:level=5,vampirism:faction=vampire]"_  
Kills all vampire players on level 5. 

### MinLevel/MaxLevel - 'vampirism:minLevel'/'vampirism:maxLevel'
Selects all players that are at least on the given level/at max on the given level.  
_Example: "/kill @e[vampirism:minLevel=7]"_  
Kills all players that are level 7 or higher (vampire and hunter)


