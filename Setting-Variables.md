#Debug

##adm_ai_debugging
Enables or diasables debugging. Can be disabled during mission, but can not be enabled again. 

**Value:** ```true```, ```false```


#General

##adm_ai_factions
The avaible factions. Must match the order and content of ```adm_*_unitTypes``` array (first side, then faction). Can not be changed during mission.

**Value:** See [factions](http://community.bistudio.com/wiki/faction) on BIKI.


##adm_ai_enemySideIndex
Sets the side of AI. This translates to an index from ```SIDE_ARRAY```. Can not be changed during mission.

**Value:** ```SIDE_EAST```, ```SIDE_WEST```, ```SIDE_IND```, ```SIDE_CIV```


##adm_ai_enemyFaction
Sets the faction of patrol AI. Can not be changed during mission.

**Value:** From 0 to the lenght - 1 of the side's array in ```adm_ai_factions```


##adm_ai_enemyCammo
Sets the cammo of AI. Can not be changed during mission.

**Value:** ```CAMMO_WOODLAND```, ```CAMMO_DESERT```, ```CAMMO_WINTER```


##adm_ai_caching
Enables or disables caching for AI. Can not be changed during mission. Use ```adm_reduce_enableCaching```, ```adm_reduce_disableCaching``` functions instead.

**Value:** ```true```, ```false```


##adm_ai_NVGs
Enables or disables NVGs for AI. Can be changed during mission, but will only take effect for newly spawned units.

**Value:** ```true```, ```false```


#Camp

##adm_camp_infFireteamSize
Sets the number of units in a camp infantry group. Can be changed during mission, but will only take effect for newly spawned groups.

**Value:** Minumum 1


##adm_camp_infWaypointAmount
Sets the number of waypoints a camp infantry group has in a zone. A group always has a default waypoint at the leader's spawn position, so in total there will be ```adm_camp_infWaypointAmount + 1``` waypoints. Can be changed during mission, but will only take effect for newly spawned groups.

**Value:** Minumum 1


##adm_camp_techFireteamSize
Sets the number of units (crew) in a camp technical group. Technicals have a driver and a gunner. Changing this number is not advised.

**Value:** Minumum 1


##adm_camp_techWaypointAmount
Sets the number of waypoints a camp technical group has in a zone. A group always has a default waypoint at the leader's spawn position, so in total there will be ```adm_camp_techWaypointAmount + 1``` waypoints. Can be changed during mission, but will only take effect for newly spawned groups.

**Value:** Minumum 1


##adm_camp_armourFireteamSize
Sets the number of units (crew) in a camp armour group. Armour have a driver, a gunner and a commander. Changing this number is not advised.

**Value:** Minumum 1


##adm_camp_armourWaypointAmount
Sets the number of waypoints a camp armour group has in a zone. A group always has a default waypoint at the leader's spawn position, so in total there will be ```adm_camp_armourWaypointAmount + 1``` waypoints. Can be changed during mission, but will only take effect for newly spawned groups.

**Value:** Minumum 1


##adm_camp_skillBoundary
Sets the range of the ability level of camp AI. See [setSkill](http://community.bistudio.com/wiki/setSkill) on BIKI. Can be changed during mission, but will only take effect for newly spawned units.

**Value:** ```[x, y]```, where ```x``` and ```y``` are between 0.0 and 1.0 and ```x <= y```


##adm_camp_aimingSpeed
Sets aiming speed of camp AI. See [AI Sub-skills](http://community.bistudio.com/wiki/AI_Sub-skills) on BIKI. Can be changed during mission, but will only take effect for newly spawned units.

**Value:** Beetween 0.0 and 1.0


##adm_camp_aimingAccuracy
Sets aiming accuracy of camp AI. See [AI Sub-skills](http://community.bistudio.com/wiki/AI_Sub-skills) on BIKI. Can be changed during mission, but will only take effect for newly spawned units.

**Value:** Beetween 0.0 and 1.0


#Patrol

##adm_patrol_infFireteamSize
Sets the number of units in a patrolling infantry group. Can be changed during mission, but will only take effect for newly spawned groups.

**Value:** Minumum 1


##adm_patrol_infWaypointAmount
Sets the number of waypoints a patrolling infantry group has in a zone. A group always has a default waypoint at the leader's spawn position, so in total there will be ```adm_patrol_infWaypointAmount + 1``` waypoints. Can be changed during mission, but will only take effect for newly spawned groups.

**Value:** Minumum 1


##adm_patrol_techFireteamSize
Sets the number of units (crew) in a patrolling technical group. Technicals have a driver and a gunner. Changing this number is not advised.

**Value:** Minumum 1


##adm_patrol_techWaypointAmount
Sets the number of waypoints a patrolling technical group has in a zone. A group always has a default waypoint at the leader's spawn position, so in total there will be ```adm_patrol_techWaypointAmount + 1``` waypoints. Can be changed during mission, but will only take effect for newly spawned groups.

**Value:** Minumum 1


##adm_patrol_armourFireteamSize
Sets the number of units (crew) in a patrolling armour group. Armour have a driver, a gunner and a commander. Changing this number is not advised.

**Value:** Minumum 1


##adm_patrol_armourWaypointAmount
Sets the number of waypoints a patrolling armour group has in a zone. A group always has a default waypoint at the leader's spawn position, so in total there will be ```adm_patrol_armourWaypointAmount + 1``` waypoints. Can be changed during mission, but will only take effect for newly spawned groups.

**Value:** Minumum 1


##adm_patrol_skillBoundary
Sets the range of the ability level of patrol AI. See [setSkill](http://community.bistudio.com/wiki/setSkill) on BIKI. Can be changed during mission, but will only take effect for newly spawned units.

**Value:** ```[x, y]```, where ```x``` and ```y``` are between 0.0 and 1.0 and ```x <= y```


##adm_patrol_aimingSpeed
Sets aiming speed of patrol AI. See [AI Sub-skills](http://community.bistudio.com/wiki/AI_Sub-skills) on BIKI. Can be changed during mission, but will only take effect for newly spawned units.

**Value:** Beetween 0.0 and 1.0


##adm_patrol_aimingAccuracy
Sets aiming accuracy of patrol AI. See [AI Sub-skills](http://community.bistudio.com/wiki/AI_Sub-skills) on BIKI. Can be changed during mission, but will only take effect for newly spawned units.

**Value:** Beetween 0.0 and 1.0


#CQC

##adm_cqc_infFireteamSize
Sets the maximum number of units in a CQC group. Can be changed during mission, but will only take effect for newly spawned groups.

**Value:** Minimum 1


##adm_cqc_forceFireEnabled
Sets whether forceFire is enabled or not. ForceFire forces CQC units to fire at enemies it can see. Can be disabled during mission, but can not be enabled again.

**Value:** ```true```, ```false```


##adm_cqc_skillBoundary
Sets the range of the ability level of CQC AI. See [setSkill](http://community.bistudio.com/wiki/setSkill) on BIKI. Can be changed during mission, but will only take effect for newly spawned units.

**Value:** ```[x, y]```, where ```x``` and ```y``` are between 0.0 and 1.0 and ```x <= y```


##adm_cqc_aimingSpeed
Sets aiming speed of CQC AI. See [AI Sub-skills](http://community.bistudio.com/wiki/AI_Sub-skills) on BIKI. Can be changed during mission, but will only take effect for newly spawned units.

**Value:** Beetween 0.0 and 1.0


##adm_cqc_aimingAccuracy
Sets aiming accuracy of CQC AI. See [AI Sub-skills](http://community.bistudio.com/wiki/AI_Sub-skills) on BIKI. Can be changed during mission, but will only take effect for newly spawned units.

**Value:** Beetween 0.0 and 1.0


#Rupture

##adm_rupture_checkTick
Sets the delay between to bleedout check in seconds. Can be changed during mission, but wont take effect until the last bleedout check has not finished.

**Value:** Minimum 1 (Small delay can slow down game)


##adm_rupture_length
Sets the time after an AI will bleedout from a hint in seconds. Can be changed during mission, but wont take effect until the last bleedout check has not finished.

**Value:** Minimum 1 (With smaller numbers, AI will bleedout sooner)


#Includes

##cqc_buildings.sqf

Building index for CQC units, this file includes the definitions of which buildings they can inhabit.

