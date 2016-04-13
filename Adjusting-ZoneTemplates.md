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