# How To Port Or Modify Maps For Vindicta

## 1 Setup
1. Create a new branch from _development_
2. Rename or duplicate – then rename – the default _Vindicta.Altis_ folder
3. Copy _mission.Template.sqm_ into the folder and rename it to _mission.sqm_
4. Load the mission in the editor. If you can NOT load it, or if it loads the wrong terrain, you have made a mistake!

## 2 Setting Up Location Sectors Modules
Location sectors are locations, like: Cities, outposts, bases, airfields, and roadblocks. You should create some of all of those to make a good Vindicta map. Roadblocks are procedurally created or player-created, they are not placed in the editor. 
The outline of a location sector is the area in which a player's Undercover UI will show the message "Military Area".

Look at existing maps, like Altis, to see how location sectors are set up. 

**NOTE:** Location sectors are part of the Vindicta addon, so you need to have it loaded to be able to place and edit them in the editor.

![](https://i.imgur.com/g33OSgd.jpg)
_What the location sector edit window looks like for a city._

Ignore all settings except for:
* **Name:** Name that will be displayed on the map GUI. Cities do not display a name as it is already drawn on the map by default, but you should still add it for debugging purposes.
* **Type:** City, Airport, Outpost, Base

Roadblocks should not be used in location sector modules.

## 3 Player Spawn Point
The template mission.sqm has one invisible spawn point. Locate it in the editor in the entity list on the left. This spawn point should be placed somewhere far away. It is used for our custom respawn screen. 

**NOTE:** You can temporarily make the spawn point marker visible by double clicking it in the entity list to turn up the alpha value. You should set the alpha back to 0 after you're done, so that it does not show in the final mission.

## 4 Allowed Areas
Allowed areas are invisible markers that create an area that allows players to pass close to an outpost without being overt. They essentially "subtract" from the location sector's area when there is no other solution.

![](https://i.imgur.com/Zi3Xjps.jpg)

To work, the center of an allowed area **(**1: **circled in blue)** needs to be inside the location sector's area (**2: **outlined in red). We use them when a location sector's shape can not be changed to not encompass a nearby road, if that road should not be part of the outpost/base/airfield. 

Use them whenever the default shapes of a location sector do not allow you to create an "incognito" area for players to pass through. For example, if a road should reasonably be "public" and not part of a military base or outpost.

**NOTE:** You should set the alpha value of the marker to 0 after you're done, so that it does not show in the final mission.

## 5 Placing Spawn Points For Ammo Boxes and Vehicles
We use the **Huron Cargo Container** (_B_Slingload_01_Cargo_F_) (circled in red below) to mark spawn points for ammo boxes, and the **HEMTT Transport** (_B_Truck_01_transport_F_) to mark spawn points for vehicles. 

![](https://i.imgur.com/G7qTu3N.jpg)
_Huron Cargo Containers and HEMTT Transports do not appear in-game like this. They are automatically replaced by faction templates._

## 6 Adding Police Stations
### TODO
Some maps have buildings that do not already have spawn points for ammo boxes. These are required for police stations. You can not place Huron Cargo Containers here, because police stations are generated automatically in buildings defined in templates.

This code can be used to get cylindrical coordinates for ammo box spawnpoints:

`// Code to get the coordinates in cylindrical form`

`_b = gBuilding;`

`_o = cursorObject;`

`_bPos = getPosATL _b;`

`_oPos = getPosATL _o;`

`_dirRel = (_bPos getDir _oPos) - (direction _b);`

`_zRel = _oPos#2 - _bPos#2;`

`_distRel = _bPos distance2D _oPos;`

`[_distRel, _dirRel, _zRel]`

## 7 Important Notes
### Make sure vehicles can quickly reach roads. Place them so that a 3 year-old without hands would be able to drive the vehicle to the road without looking. The AI will otherwise get stuck.
### Do not block roads if you place objects like H-Barriers, walls or cargo posts.
### Spawn points for static weapons are created automatically on large military cargo towers and military cargo posts.
### Place at least two Huron Cargo Containers per outpost, base, or airport; preferrably more.
### Right now you should have at least one airport per map, as the enemy can only get reinforcements through airports.
### You can place some objects like H-Barriers or fences, but you should NOT place hundreds of fences or walls. Try to choose locations that already have some natural/pre-placed objects around them, and only require minimal additional defences.

## 8 Additional Notes
* The Altis map's allowedareas are all named "Syrta Checkpoint". Ignore that. The name field is unused.


