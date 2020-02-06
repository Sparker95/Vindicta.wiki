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

![](https://i.imgur.com/g33OSgd.jpg)
_What the location sector edit window looks like for a city._

Ignore all settings except for:
* **Name:** Applies to all except type city, which has no display name
* **Type:** City, Airport, Outpost, Base

Roadblocks are generated automatically and are not placed in the editor. 

## Allowed Areas
Allowed areas are invisible markers that create an area that allows players to pass close to an outpost without being overt. They essentially "subtract" from the location sector's area when there is no other solution.

![](https://i.imgur.com/Zi3Xjps.jpg)

To work, the center of an allowed area **(**1: **circled in blue)** needs to be inside the location sector's area (**2: **outlined in red). We use them when a location sector's shape can not be changed to not encompass a nearby road, if that road should not be part of the outpost/base/airfield. 

## Placing Spawn Points
We use the **Huron Cargo Container** (_B_Slingload_01_Cargo_F_) (circled in red below) to mark spawn points for ammo boxes, and the **HEMTT Transport** (_B_Truck_01_transport_F_) to mark spawn points for vehicles. 

![](https://i.imgur.com/G7qTu3N.jpg)

# Adding Police Stations
### TODO

Code for cylindrical coordinates:

**// Code to get the coordinates in cylindrical form**
**_b = gBuilding;**
**_o = cursorObject;**
**_bPos = getPosATL _b;**
**_oPos = getPosATL _o;**
**_dirRel = (_bPos getDir _oPos) - (direction _b);**
**_zRel = _oPos#2 - _bPos#2;**
**_distRel = _bPos distance2D _oPos;**
**[_distRel, _dirRel, _zRel]**


# Additional Notes
* The Altis map's allowedareas are all names Syrta Checkpoint. Ignore that. The name field is not used.
*


