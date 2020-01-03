### Intro
Vindicta is a sandbox scenario where your main goal is to liberate the island from enemy occupation. Right now the end criteria is controling all the airfields, but it might change in the future.

### Controls - In-Game Menu
If you are reading this, congratulations! You have navigated to the in-game menu and opened the tutorial tab. There isn't anything else special you need to know about the controls.

### Setting up the scenario
In the 'Create' tab you must set up the initial conditions and enemy factions of the scenario. Once the game world is generated, these settings can not be changed.

### Saving and loading
The scenario can save the game state with minimal detail. It saves the composition of all garrisons and such things, but it doesn't save, for instance, the position and damage of units. All the data is saved in vars.arma3profile, each save takes several megabytes, and Arma reads and writes this file quite often, so keep the save amount minimal.

### Start of the game
At start you are able to infinitely respawn at a random town with basic weapons. Some enemy outposts and bases are occupied and some are empty. At start of the game you can freely move around the island without any troubles and the amount of enemies is generally low.

### Intel
Gaining intel is the key for defeating the enemy. All the gathered intel about enemy is shared between all players of same side. Intel can be viewed through the map UI.
There are two types of intel:
1. Intel about locations - what amount of units enemy has at each location.
2. Intel about past, active, or future actions performed or planned to be performed by the enemy commander: reinforcements, attacks, etc.

### Intel about commander actions
If you have intel about, for instance, an enemy reinforcement to happen after some time, you will automatically receive an update if that enemy action gets aborted, simply becuase we don't want to make players waste their time much.

### Obtaining intel - civilians
You can talk to civilians to get some knowledge about nearby military locations and police stations.

### Obtaining intel - tactical tablets
Enemies have tactical tablets with them. Read them carefully. It also has information about the current order of the squad.

### Obtaining intel - radio, cryptokeys
Picture - show the antenna objects
If you own a location which has any of the radio equipment objects (see picture), you can use them to intercept enemy communications. Antennas can intercept radio signals within several kilometers from enemy, but only if you have obtained radio cryptokeys from this territory. Cryptokeys can be found at military tactical tablets. They must be activated at any radio you own before you can start intercepting intel. Cryptokeys are automatically copied to your 'Notes' tab, from which you can copy them and to activate at the radio.

### Persistence
Every infantry unit and every vehicle at every location is persistent. They do not respawn, with only several exceptions:
1. Military reinforcements spawn only at airfields owned by enemy.
2. Police reinforcements are infinite.
3. Civilians are infinite.

### Construction resources
Picture - show construction resources
Construction resources are spent to create new camps, outposts or roadblocks, or to build new objects at them. They can be found in ammo boxes of enemies.

### Location infantry capacity
Picture - show where it's shown at the intel panel
Every location has infantry capacity calculated from buildings at the territory of that location. This number limits how many soldiers you can keep at a location. You can not respawn at a location you own if it has zero infantry capacity. When creating a new location, all the buildings at its territory are added to it, so it makes sense to organize camps near existing houses to save resources. Or you can build a tent to increase the infantry capacity.

### Respawn
You can respawn at all friendly locations controlled by your faction, if they have infantry capacity above zero. Also when creating camps, they also enable respawn in nearby cities, in case you run out of vehicles.

### Limited Arsenal
Picture - show one of the boxes?
Limited Arsenal is the main interface to manage gathered weapons in the mission. All the cargo boxes you can create through the build menu have the limited arsenal enabled. Enemy cargo boxes have only plain Arma inventory.

### Recruiting
Performing actions against enemies in cities raises civilian activity. You can also agitate civilians by talking to them or by liberating them.

### High command
The scenario has a custom interface to command your own forces. Click on a friendly garrison, split it, then give an order to the detached garrison. Bots can also manage all the vehicles you have assigned to them, if they have enough crew to operate them.

### !IMPORTANT! Current limitations
1. To save vehicles, they must be attached to a friendly garrison. Use the appropriate action when looking at a vehicle.
2. When placed very close to each other, vehicles will respawn not at their proper position, but at a nearest road. Don't place vehicles too close to each other or to buildings.
3. Bots can't transport static weapons and cargo boxes with them. Don't try to give a static weapon to a garrison and give it an order to move somewhere.
4. Arma bots generally can't drive and often get stuck everywhere. Infantry often gets stuck in buildings. Sometimes scenario's AI system teleports bots to their destination in hope to make them unstuck. 
