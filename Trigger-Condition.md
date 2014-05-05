### Active at start
This is the standard way to activate a zone. Setting `Activation` to `None` and `Condition` to `true`, will activate the trigger at mission start.

### Activation by player presense
There is a function that detects if a player is within 1800 metres of a zone. Set `Activation` to `None` and `Condition` to `[thisTrigger] call adm_api_fnc_isPlayerNearZone`.

### Activation by trigger's detection
You can use the trigger's default behaviour to activate the zone. For example the trigger can be activated by detecting a BLUFOR unit. For detailed trigger behaviour read the offical (BIKI page)[https://community.bistudio.com/wiki/Mission_Editor%3A_Triggers] or [Killzone Kid's blog](http://killzonekid.com/arma-scripting-tutorials-triggers/).

### Activation by Condition
Zones can be activated by any SQF expression that can be evaluated to `true` or `false`. Set `Activation` to `None` and `Condition` to the desired expression. 
For example, if you want to activate the zone when the global variable `isRiverCrossed` eqauls `true`, just set `Condition` to `isRiverCrossed`.