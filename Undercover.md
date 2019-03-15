WIP

### **Basic idea of the Undercover script**

**What Undercover does NOT do:** Determine if an enemy sees the player. It rather gets that information from the _SensorGroupTargets_ class.

**What Undercover does instead:** Determine if the player _appears_ to be a hostile in his current outfit, stance, movement speed, behaviour, distance to enemies, IF seen by an enemy.

### **Undercover Monitor**

The Undercover monitor calculates a final 'suspicion' variable each interval:
* **Suspicion < 1**: Player unit is captive (civilian to the enemy)
* **Suspicion >= 1**: Player unit is **_not_** captive (hostile to the enemy)

Some components of suspicion:
* Equipment suspicion
* Stance suspicion
* Movement speed suspicion

There are also some actions that increase suspicion temporarily:
* Firing a weapon
* Holding binoculars while **seen** by an enemy
* Opening your inventory while **seen** by an enemy

### **In Vehicles**

Suspicion in vehicles works a little differently:
* Weapons only count when exposed, for example on the back of an offroad truck
* Since the game automatically hides NVGs and backpacks while inside a car, they don't count towards suspicion
* If the equipment is suspicious enough, player may be undercover until they get within range of an enemy who spots them
* If the player is not visible from outside they can't be seen by an enemy

All of this is to prevent enemies from identifying a civilian car as enemy from any distance, even when it shouldn't be possible to see inside the car. (e.g. from 600m away)

### **Wanted state**

Player unit goes into wanted state:
* If player is **seen** by an enemy while suspicion is >= 1

In wanted state most calculations are skipped, and the player unit's suspicion is locked at 1. Player unit can break out of the wanted state in a few ways:
* Kill all members of the enemy group that last spotted the player
* Leave a marker that is created when the player unit enters wanted state
* Remain unseen by enemies for a defined amount of time (~10 min)

The purpose of the wanted state is to prevent players from going undercover right in front enemies because the AI may lose sight of the player for seconds, even when the player is right in front of them. We also want to avoid scenarios in which a player attacks enemy units, then undresses to walk away undercover.

### **Global Variables**

Global variables attached to each player unit by the Undercover monitor:

**bExposed**  
False if player is hidden inside a vehicle, true if player is on foot or not completely hidden inside a vehicle.

**bWanted**  
True if wanted, false if not.

**bSuspicious**  
True if suspicion >= "suspicious value" & suspicion < 1.

**TODO:** Add consequences to being suspicious, such as being searched or arrested.


