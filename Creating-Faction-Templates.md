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



