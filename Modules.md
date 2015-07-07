Admiral 0.8 introduced modules in lieu of triggers for creating zones, this will walk you through the basics of setting them up.

#Install
* Copy the `admiral/` folder to the mission's root directory.
* Insert this code snippet at the end of `init.sqf`:

```
// The default player names of headless client. If your HC has a different name, add it to the array below and uncomment it.
//adm_hc_defaultNames = ["HC", "HeadlessClient"];

call compile preProcessFileLineNumbers "admiral\admiral_init.sqf";
```

* Insert `#include "admiral\admiral.h"` line into the `description.ext` file.

#Patrol Zones
## Standalone modules
Once you've completed the install open the editor and press F7 or select ```Modules``` from the list on the right:

![Editor view](http://www.ark-group.org/files/admiral/patrol/modules.png)


From the list find ```Admiral```

![Editor view](http://www.ark-group.org/files/admiral/patrol/modules2.png)

Now from the sub-menu select ```Patrol Zone``` and you'll be greeted by the settings for your zone.

![Patrol Settings](http://www.ark-group.org/files/admiral/patrol/patrol_settings.png)

###Zone Configurations

#####Name
* *Reqired:* No
* *Types:* All
* *Value:* Valid global variable name
* *Description:* Similar to a trigger's name, the zone will be available as a global variable with the given name. For example given the `["name", "patrol1"]` entry, you will be able to reference the zone with `patrol1` global variable.

#####Axis A + B
* *Reqired:* Yes
* *Types:* All
* *Value:* Numerical
* *Description:* The axis of the zone you want the module to create, example shows 250m by 250m zone.

#####Angle
* *Reqired:* Yes
* *Types:* All
* *Value:* Numerical (0-359)
* *Description:* The angle of the zone, 0 being dead north, 180 being dead south.

#####Shape
* *Reqired:* Yes
* *Types:* All
* *Value:* Binary (Rectangle/Ellipse)
* *Description:* Shape of the zone that will be created

#####Infantry/Technical/Armour Pool
* *Reqired:* Yes
* *Types:* All
* *Value:* Numerical
* *Description:* The number of groups from each individual pool in the module area.

#####Unit Template
* *Reqired:* No
* *Types:* All
* *Value:* One of the available [unit templates](https://github.com/kami-/admiral/wiki/Unit-Templates);
* *Default:* Based on zone type either `adm_camp_defaultUnitTemplate`, `adm_patrol_defaultUnitTemplate`or `adm_cqc_defaultUnitTemplate `
* *Description:* Sets the [unit template](https://github.com/kami-/admiral/wiki/Unit-Templates) used by the zone.

#####Zone Template
* *Reqired:* No
* *Types:* All
* *Value:* One of the available [zone templates](https://github.com/kami-/admiral/wiki/Zone-Templates);
* *Default:* Based on zone type either `adm_camp_defaultZoneTemplate`, `adm_patrol_defaultZoneTemplate`or `adm_cqc_defaultzoneTemplate `
* *Description:* Sets the [zone template](https://github.com/kami-/admiral/wiki/Zone-Templates) used by the zone.

Once you've set the modules to your liking you can start your mission and view the debug to check the zone has spawned correctly.


![Debug View](http://www.ark-group.org/files/admiral/patrol/debug1.png)

## Synced modules
If you want to specify the zone area you can ```synchronize``` the module to a trigger. To do this place a trigger and make sure the condition is set to ```true```. Specify any other values you want here such as ```shape```, ```angle``` and ```axis```.

![Trigger Settings](http://www.ark-group.org/files/admiral/patrol/trigger_settings.png)

Press F7 or select ```modules``` from the side menu, now from the sub-menu select ```Patrol Zone``` and specify the settings you want for the module, because you are syncing from a trigger you **don't** need to specify ```shape```, ```angle``` and ```axis``` they will be ignored!

![Patrol Settings](http://www.ark-group.org/files/admiral/patrol/patrol_settings.png)

Then press F5 or select ```synchronize``` from the editor menu and connect the zone to the module. 

**Additional note:** You can synchronize multiple triggers to one module, each trigger will be a carbon copy of the others.

![Synced Trigger](http://www.ark-group.org/files/admiral/patrol/trigger_sync.png)

Once you've set the modules to your liking you can start your mission and view the debug to check the zone has spawned correctly.


![Debug View](http://www.ark-group.org/files/admiral/patrol/debug2.png)

#CQC Zones
## Standalone modules
Once you've completed the install open the editor and press F7 or select ```Modules``` from the list on the right:

![Editor view](http://www.ark-group.org/files/admiral/cqc/modules.png)


From the list find ```Admiral```

![Editor view](http://www.ark-group.org/files/admiral/cqc/modules2.png)

Now from the sub-menu select ```CQC Zone``` and you'll be greeted by the settings for your zone.

![CQC Settings](http://www.ark-group.org/files/admiral/cqc/cqc_settings.png)

###Zone Configurations

#####Name
* *Reqired:* No
* *Types:* All
* *Value:* Valid global variable name
* *Description:* Similar to a trigger's name, the zone will be available as a global variable with the given name. For example given the `["name", "cqc1"]` entry, you will be able to reference the zone with `cqc1` global variable.

#####Axis A + B
* *Reqired:* Yes
* *Types:* All
* *Value:* Numerical
* *Description:* The axis of the zone you want the module to create, example shows 100m by 100m zone. **The maximum zone size for CQC is 400 by 400m.**

#####Angle
* *Reqired:* Yes
* *Types:* All
* *Value:* Numerical (0-359)
* *Description:* The angle of the zone, 0 being dead north, 180 being dead south.

#####Shape
* *Reqired:* Yes
* *Types:* All
* *Value:* Binary (Rectangle/Ellipse)
* *Description:* Shape of the zone that will be created

#####Pool
* *Reqired:* Yes
* *Types:* All
* *Value:* Numerical
* *Description:* The number of units spawned in the module area

#####Minumum Height
* *Reqired:* Yes
* *Types:* All
* *Value:* Numerical
* *Description:* The minimum height that the units can spawn in, useful for ensuring they're only on balconies/rooftops etc.

#####Unit Template
* *Reqired:* No
* *Types:* All
* *Value:* One of the available [unit templates](https://github.com/kami-/admiral/wiki/Unit-Templates);
* *Default:* Based on zone type either `adm_camp_defaultUnitTemplate`, `adm_patrol_defaultUnitTemplate`or `adm_cqc_defaultUnitTemplate `
* *Description:* Sets the [unit template](https://github.com/kami-/admiral/wiki/Unit-Templates) used by the zone.

#####Zone Template
* *Reqired:* No
* *Types:* All
* *Value:* One of the available [zone templates](https://github.com/kami-/admiral/wiki/Zone-Templates);
* *Default:* Based on zone type either `adm_camp_defaultZoneTemplate`, `adm_patrol_defaultZoneTemplate`or `adm_cqc_defaultzoneTemplate `
* *Description:* Sets the [zone template](https://github.com/kami-/admiral/wiki/Zone-Templates) used by the zone.

Once you've set the modules to your liking you can start your mission and view the debug to check the zone has spawned correctly.


![Debug View](http://www.ark-group.org/files/admiral/cqc/debug1.png)

## Synced modules
If you want to specify the zone area you can ```synchronize``` the module to a trigger. To do this place a trigger and make sure the condition is set to ```true```. Specify any other values you want here such as ```shape```, ```angle``` and ```axis```.

![Trigger Settings](http://www.ark-group.org/files/admiral/patrol/trigger_settings.png)

Press F7 or select ```modules``` from the side menu, now from the sub-menu select ```CQC Zone``` and specify the settings you want for the module, because you are syncing from a trigger you **don't** need to specify ```shape```, ```angle``` and ```axis``` they will be ignored!

![CQC Settings](http://www.ark-group.org/files/admiral/cqc/cqc_settings.png)

Then press F5 or select ```synchronize``` from the editor menu and connect the zone to the module. 

**Additional note:** You can synchronize multiple triggers to one module, each trigger will be a carbon copy of the others.

![Synced Trigger](http://www.ark-group.org/files/admiral/cqc/trigger_sync.png)

Once you've set the modules to your liking you can start your mission and view the debug to check the zone has spawned correctly.


![Debug View](http://www.ark-group.org/files/admiral/cqc/debug2.png)