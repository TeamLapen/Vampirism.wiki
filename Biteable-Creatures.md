# Biteable Creatures
In Vampirism you can bite several creatures to get blood.  
Sometimes they even become vampires and act different.  

## Adjusting the values / Adding new biteable creatures 
If you want to adjust the amount of blood a creature gives, follow this instructions:  
1. Go to your .minecraft/config/vampirism directory  
2. Create a vampirism_blood_values.txt file  
3. Set a blood value by adding a line "<entity_name>=<value>"  
To find out an entity's name, spawn one and use the "/vampirism-test entity" command near to it. One or more names should pop up, choose the one that sounds right.    

These values will overwrite any default values.
The resulting file should look similar to [here](https://github.com/TeamLapen/Vampirism/blob/aec60d2086c88093f7cf854e0327e98295994201/src/main/resources/blood_values/default_blood_values.txt).  
If you have added values for a larger amount of modded mobs, please send them to us so we can add them as defaults.  

## Adding a new convertible creature
If you want a certain creature to be convertible to a vampire version.  
You first need to create a overlay image. It has to have the size of entity's texture and has to be see-though. Anything in this image will be rendered over the original entity texture.  
Example (Cow): [Image](https://raw.githubusercontent.com/TeamLapen/Vampirism/aec60d2086c88093f7cf854e0327e98295994201/src/main/resources/assets/vampirism/textures/entity/vanilla/cow_overlay.png)  
Then contact the mod authors of Vampirism. Other mods can add creatures over the [API](https://github.com/TeamLapen/Vampirism/wiki/API).


