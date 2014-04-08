#Install

Copy the ```admiral/``` folder to the mission's root directory. Insert this code snippet at the end of init.sqf:
```
// The default player names of headless client. If your HC has a different name, add it to the array below and uncomment it.
//adm_hc_defaultNames = ["HC", "HeadlessClient"];

call compile preProcessFileLineNumbers "admiral\admiral_init.sqf";
```

#Using zones

Currently there are 3 types of zones, CQC for urban environments, Camps for reinforcements/wave attacks and Patrolling for patrolling a given area.

##CQC

Used for urban combat. AI will spawn inside buildings and react to player presence. By default CQC AI is forced to look and fire at the closest enemy, if their line of sight is not blocked. This functionality significantly increases the reaction time of the AI, but it can be turned off. The spawned infantry should stay at their spawn position, but they may move around. Spawned units are selected from the file [unitType array](UnitTypes.md). Only infantry can be spawned with the CQC zones.

###Configuration

![CQC Minimal requirements](https://bitbucket.org/_kami/404_ai/wiki/img/cqc_min.png "CQC Minimal requirements")

These are the minimal requirements for a trigger to work as a CQC zone:

* **Axes:** Must be **below 500**, otherwise there's a chance that CQC triggers won't initialize properly.
* **Text:** Must be ```cqc```, else it won't be recognized as CQC zone.
* **Trigger activation:** A zone won't spawn units until the trigger has been activated. Read about it [here](TriggerActivation.md).
* **On Act.:** Must have the statement ```[thisTrigger, [["pool", x]]] call adm_common_fnc_setConfig;```, where:
    * ```x``` is the **MAXIMUM** number of units that could spawn.

These are the additional arguements that you can use to customise the CQC zones further:

* **Minimum height:** Minimum height can be specified to force units to only spawn above ```y``` metres using the argument ```["minHeight", y]```

An example call would look like: ```[thisTrigger, [["pool", 20], ["minHeight", 2]]] call adm_common_fnc_setConfig;```

##Patrol

Used for patrolling an area. AI will follow waypoints and react to player presence. If an enemy is encountered the AI will try to call for reinforcements. AI will fight until the enemy is dead, or is out of range. Infantry, technicals and armour can be spawned by the zones. Spawned units are selected from the [unitType array](UnitTypes.md).

###Configuration

![Patrol Minimal requirements](https://bitbucket.org/_kami/404_ai/wiki/img/patrol_min.png "Patrol Minimal requirements")

These are the minimal requirements for a trigger to work as a Patrol zone:

* **Text:** Must be ```patrol```, else it won't be recognized as Patrol zone.
* **Trigger activation:** A zone won't spawn units until the trigger has been activated. Read about it [here](TriggerActivation.md).
* **On Act.:** Must have the statement ```[thisTrigger, [["pool", [x,y,z]]]] call adm_common_fnc_setConfig;```, where:
    * ```x```, ```y```, ```z``` are the number of infantry, technical and armour groups that will be spawned.

###Move

Calling the function ```[_zone, _position, _triggerArea] call adm_patrol_fnc_moveZone``` will move the zone to ```_position```. ```_triggerArea``` will change the shape and size of the zone, but can be omitted. Moving the zone will create new waypoints for the zone's groups at the new position. This works like DAC zone movement.

###Follow

Calling the function ```[_zone,_object,_delay,_triggerArea] call adm_patrol_fnc_followZone``` will make the zone follow the given ```_object```. _delay is the time elapsed between zone position updates (Keep delay as high as possible). ```_triggerArea``` will change the shape and size of the zone, but can be omitted. The zone's groups will follow the ```_object```. If you want a zone to follow a player/unit, use follow instead of moving the zone manually, becasue follow is more efficient.
To stop a zone from following an object use ```[_zone] call adm_patrol_fnc_stopFollowZone```.

##Camps

Used for spawning multiple waves of AI. There are three types of camps. Periodic, ondemand and random. All of them use the same basic camp mechanic. Spawned groups will randomly choose from the available paths and follow it. Every path has an patrol zone at their last waypoint. When a group reaches the end of a path, it will start patrolling at the end zone.
The difference between camp types are the number of groups spawned and when they are spawned.

###Configuration

These are the minimal requirements for a trigger to work as a Camp zone:

![Camp in editor](https://bitbucket.org/_kami/404_ai/wiki/img/camp_example.png "Camp in editor")

Every camp zone must have at least one path. A path is a game logic that has at least 1 waypoint and is inside the camp's trigger area.

![Path in editor](https://bitbucket.org/_kami/404_ai/wiki/img/path_example.png "Path in editor")

By default paths allow infantry, technicals and armour to use them. To limit the usage of a path by group type:

* **Initialization:** ```this setVariable ["usedBy", [x,y,z]];```, where:
    * ```x```, ```y```, ```z``` set if infantry, thecnicals and armour can take this path. ```true``` for allowing and ```false``` for disallowing path usage.

![Camp Minimal requirements](https://bitbucket.org/_kami/404_ai/wiki/img/camp_min.png "Camp Minimal requirements")

* **Text:** Must be ```camp```, else it won't be recognized as Camp zone.
* **On Act.:** Must have the statement ```[thisTrigger, [["type", t],["pool", [px,py,pz]],["wave", [wx,wy,wz]],["campDelay", cd]]] call adm_common_fnc_setConfig;```, where:
    * ```t``` is the camp type and can be either ```periodic```, ```ondemand``` or ```random```.
    * ```px```, ```py```, ```pz``` are the number of infantry, technical and armour groups that will be spawned. If you want infinite number of groups use ```[-1, -1, -1]```.
    * ```wx```, ```wy```, ```wz``` are the number of infantry, technical and armour groups that will be spawned in one wave.
    * ```cd``` is the delay between checks to spawn a wave.

Each camp type has additional requirements to work correctly.

#### Periodic

Groups spawn after given time elapsed.

* **On Act.:** Statement ```[thisTrigger, [["type", t],["pool", [px,py,pz]],["wave", [wx,wy,wz]],["campDelay", cd]]] call adm_common_fnc_setConfig;```  
must have additional arguments  
```[thisTrigger, [["type", t],["pool", [px,py,pz]],["wave", [wx,wy,wz]],["campDelay", cd], ["groupDelay", [gx,gy,gz]]]] call adm_common_fnc_setConfig;```
    * ```gx```, ```gy```, ```gz``` are the delays between infantry, technical and armour group spawns.
    
#### Ondemand

Wave determines the number of groups to be alive at any time. If a group dies the zone will respawn that group from the pool.

Ondemand doesn't require additional arguments.

#### Random

Group types have different chances to spawn. If a group type can spawn, the number of actual groups spawned is randomized between 0 and the wave size.

* **On Act.:** Statement ```[thisTrigger, [["type", t],["pool", [px,py,pz]],["wave", [wx,wy,wz]],["campDelay", cd]]] call adm_common_fnc_setConfig;```  
must have additional arguments  
```[thisTrigger, [["type", t],["pool", [px,py,pz]],["wave", [wx,wy,wz]],["campDelay", cd], ["spawnChance", [sx,sy,sz]]]] call adm_common_fnc_setConfig;```
    * ```sx```, ```sy```, ```sz``` are the chances of infantry, technical and armour groups spawning in percentage.

###Disable
To disable a camp zone use ```[_zone] call adm_camp_fnc_disableCamp```.