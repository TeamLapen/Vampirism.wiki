# Biteable Creatures
In Vampirism you can bite several creatures to get blood.  
Sometimes they even become vampires and act different.  

## Adjusting the values / Adding new biteable creatures 
#### Users and mod pack creator
_If you want to adjust the amount of blood a creature gives, follow these instructions_
1. Go to your .minecraft/config/vampirism directory  
2. Create a vampirism_blood_values.txt file  
3. Set a blood value by adding a line "<entity_name>=<value>"  

To find out an entity's name, spawn one and use the "/vampirism-test entity" command near to it. One or more names should pop up, choose the one that sounds right.    

You also can change the blood value of all creatures at once by changing `minecraft:multiplier=10` to something else (must be an integer). All blood values are multiplied by this divided by 10. 

These values will overwrite any default values.
The resulting file should look similar to [here](https://github.com/TeamLapen/Vampirism/blob/aec60d2086c88093f7cf854e0327e98295994201/src/main/resources/blood_values/default_blood_values.txt).  
If you have added values for a larger count of modded mobs, please send them to us so we can add them as defaults.  

#### Mod authors
If you want to add blood values for your creatures, you can either use the [API](https://github.com/TeamLapen/Vampirism/wiki/API) or (starting with Vampirism 1.4) send a Inter-Mod-Communication-Message via Forge:

Use `FMLInterModComms#sendMessage(String, String, NBTTagCompound)` during pre-init or init to send a IMCMessage.  
Set `blood-value` as key and send a `NBTTagCompound` containing a String `id` with the entity id (yourmodid:entity) and a Integer `value` containing the blood value.

## Adding a new convertible creature
_If you want a certain creature to be convertible to a vampire version, follow these instructions._
You first need to create a overlay image. It has to have the size of entity's texture and has to be see-though. Anything in this image will be rendered over the original entity texture.  
Example (Cow): [Image](https://raw.githubusercontent.com/TeamLapen/Vampirism/aec60d2086c88093f7cf854e0327e98295994201/src/main/resources/assets/vampirism/textures/entity/vanilla/cow_overlay.png)  

- First get the texture of the creature (either it is available e.g. on Github, or you have to open the mod file (as zip, e.g. using 7zip, or by changing the file ending to .zip) and navigate to 'resources/assets...').
- Then the file with an image tool that supports layers (e.g. GIMP or Photoshop). Create a new transparent layer and draw the 'converted changes' (e.g. red eyes) into this layer.
- Afterwards make the base layer invisible and only export your own drawings. Send the image to me (vampirism@maxanier.de)
- If you want to test how it looks in-game beforehand, you can save the complete image (with base layer) and put it into a resource pack (at the same path as you found it in the mod's file).

Then contact the mod authors of Vampirism (e.g. send the image to `vampirism@maxanier.de`).
If you are a mod author consider making your modded creatures convertible using the [API](https://github.com/TeamLapen/Vampirism/wiki/API).


