# How To Port Or Modify Maps For Vindicta

## Setup
1. Create a new branch from _development_
2. Rename or duplicate – then rename – the default _Vindicta.Altis_ folder
3. Copy one of the mission.sqm files into the new folder
4. You will probably want to delete most static objects, but keep existing units, because they are used to set up available multiplayer slots

### Example For Modifying The Existing Livonia Map
1. Rename Vindicta.Altis to _Vindicta.Enoch_
2. Take the _mission.Enoch.sqm_ from the project root folder and drop it into _Vindicta.Enoch_
3. Rename _mission.Enoch.sqm_ to _mission.sqm_

**NOTE:** Arma needs the correct ".mapname" extension on the folder, or it will load on the wrong map, so .Altis for Altis, .Enoch for Livonia, etc

## Setting Up Locations
Look at existing maps, like Altis, to see how location sectors are set up. Location sectors are part of the Vindicta addon, so you need to have it loaded to be able to place and edit them in the editor.

1. 



