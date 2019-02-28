WIP


### **Undercover Monitor**

The Undercover monitor is supposed to check the player unit's equipment, stance, movement speed, and general "behaviour" for 'suspiciousness'. To do that it calculates a suspicion variable every interval, and sets the attached player unit captive or not captive based on the result:
* **Suspicion < 1**: Player unit is captive (civilian to the enemy)
* **Suspicion >= 1**: Player unit is **_not_** captive (hostile to the enemy)

The Undercover monitor also receives messages from _SensorGroupTargets_ telling it about enemy units that currently see the player unit. 

### **Wanted state**

Player unit goes into wanted state:
* If player is seen by enemy while suspicion is >= 1
* If SMON_MESSAGE_COMPROMISED message is sent to player unit's Undercover monitor

In wanted state most calculations are skipped, and the player unit's suspicion is locked at 1. Player unit can break out of the wanted state in a few ways:
* Kill all members of the enemy group that spotted the player, putting him in the wanted state
* Leave a pre-defined area marker that is created when the player unit enters wanted state
* Remain unseen by enemies for a pre-defined amount of time (currently 10 min)
* ... add more conditions?

The purpose of the wanted state is to prevent players from going undercover right in front enemies because the AI may lose sight of the player for seconds, even when the player is right in front of them. We also want to avoid scenarios in which a player attacks enemy units, then undresses to lose suspicion and walk away undercover. 

### **Global Variables**

Global variables attached to each player unit by the Undercover monitor:


**UNDERCOVER_EXPOSED** 

False if player is hidden inside a vehicle, true if player is on foot or not completely hidden
 

**UNDERCOVER_WANTED**  
   
True if wanted


**UNDERCOVER_SUSPICIOUS**

True if suspicion >= "suspicious value" & suspicion < 1


