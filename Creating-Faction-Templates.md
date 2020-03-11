# Creating New Faction Templates
This guide will explain how to create a new faction template, where to find current templates, and what to look out for when making a new template.

## Copy an Existing Template
Navigate to **Templates/Factions** and make a copy of **NATO.sqf**. Make sure to use this template, and not the default template, or other custom templates. This way you are less likely to introduce errors. The NATO template contains vanilla Arma 3 units only, so a mistake should not cause any problems or missing addon dependencies.


## Editing Units
Let's take a look at the first part of the file: infantry classnames.

`_inf = [];`

`_inf resize T_INF_SIZE;`

`_inf set [T_INF_DEFAULT,  ["B_Soldier_F"]]; // = 0 Default if nothing found`

`_inf set [T_INF_SL, ["B_Soldier_SL_F"]]; // = 1`

`_inf set [T_INF_TL, ["B_Soldier_TL_F"]]; // = 2`

You should ignore the first unit, _T_INF_DEFAULT_, and start editing at _T_INF_SL_.


## Editing a Classname

`_inf set [T_INF_TL, ["CLASSNAME IN QUOTES"]];`

Example: 

`_inf set [T_INF_TL, ["B_Soldier_TL_F"]];`


## Changing Display Names For The Map UI
You can rename classes for the Map UI, in case you have added a vehicle that does not match its description. Let's take a look at the names in **NATO.sqf**. Here is the line for the IFV:

`//(T_NAMES select T_VEH) set [T_VEH_IFV, "IFV"];`

Uncomment the line and rename it. I'm going to rename it "Offroad":

`(T_NAMES select T_VEH) set [T_VEH_IFV, "Offroad"];`

## Important Notes
* Do not comment out or remove lines for classnames completely. This is only going to cause errors if the unit is used at some point in the future. The template should inherit the default template, so if a classname is not overriden by your template, you can instead see which unit is spawning in as a vanilla unit, and change it.
* Do not use an empty classname (like so: []) or an empty string for a classname (like so: ""). This will cause an error.
* For clarity, try to keep line numbers the same. This makes it easier to compare to the default NATO template to spot errors.
* Keep in mind that there is an enemy progression from MRAPs to IFVs/APCs to tanks. If your template is not going to have tanks try to replace those with something equivalent.


