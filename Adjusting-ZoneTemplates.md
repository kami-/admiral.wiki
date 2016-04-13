For some missions you might want to adjust the default zone templates, these can be used to micromanage the all the values admiral uses for AI, such as skill, waypoint behavior or fire team size.

## Admiral.h

In the ```admiral\admiral.h``` file simple add the following code and modify it to the values required. Defaults can be found [here](https://github.com/kami-/admiral/blob/66e09c4a2e33f16d701e7848aa7a60115b9ea7d6/admiral/zone_templates.h). In the following example we've changed ```waypointBehaviours``` to be ```"SAFE"``` for patrols rather than ```"AWARE", "SAFE"```.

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

## Notes

Do not adjust the skills unless you know 100% what you're doing, skills are part of a complex formula that includes server-side multipliers so your local representation of skills might not match their server-side counterparts.