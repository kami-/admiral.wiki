For some missions you might want to adjust the default zone templates, these can be used to micromanage the all the values admiral uses for AI, such as skill, waypoint behavior or fire team size.

## admiral.h

In the ```admiral\admiral.h``` file simple add the following code and modify it to the values required. Defaults can be found [here](https://github.com/kami-/hull3/blob/b951cfaea38be0c624eb7ead6035da8593c242ff/hull3/mission_params.h). In the following example we've changed ```waypointBehaviours``` to be ```SAFE``` for patrols rather than ```SAFE,AWARE```.

```c++
class ZoneTemplates {
        class Camp {
            infFireteamSize = 4;
            infWaypointAmount = 4;
            techWaypointAmount = 3;
            armourWaypointAmount = 3;
            waypointBehaviours[] = {"AWARE"};
            aimingAccuracy = 0.2;
            aimingShake = 0.2;
            aimingSpeed = 0.65;
            endurance = 0.5;
            spotDistance = 0.65;
            spotTime = 0.2;
            courage = 0.4;
            reloadSpeed = 0.3;
            commanding = 0.5;
            general = 0.7;
        };

        class Patrol {
            infFireteamSize = 4;
            infWaypointAmount = 4;
            techWaypointAmount = 3;
            armourWaypointAmount = 3;
            waypointBehaviours[] = {"SAFE"};
            aimingAccuracy = 0.2;
            aimingShake = 0.2;
            aimingSpeed = 0.65;
            endurance = 0.5;
            spotDistance = 0.65;
            spotTime = 0.2;
            courage = 0.4;
            reloadSpeed = 0.3;
            commanding = 0.5;
            general = 0.7;
        };

        class Cqc {
            infFireteamSize = 4;
            aimingAccuracy = 0.2;
            aimingShake = 0.1;
            aimingSpeed = 1;
            endurance = 0.5;
            spotDistance = 0.4;
            spotTime = 0.1;
            courage = 0.4;
            reloadSpeed = 0.1;
            commanding = 1;
            general = 1;
        };
    };
```

## Description.ext
If you've set specific time/weather values you will also want to make sure that the ```description.ext``` selects these by default. You can see the default file [here](https://github.com/kami-/hull3/blob/master/hull3.Altis/description.ext). In the following example we've set 
```c++ 
default = 0;
``` 
which means Dawn is the default parameter that is selected as it's the first in the array.

```c++
    class Hull3_TimeOfDay {
        title = "Time of Day";
        values[] = {0,1,2,3,4,5,6,7};
        texts[] = {"Dawn", "Early Morning", "Morning", "Noon", "Afternoon", "Evening", "Dusk", "Night"};
        default = 0;
        code = "hull3_mission_timeOfDay = %1";
    };
```