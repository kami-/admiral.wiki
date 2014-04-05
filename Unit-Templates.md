Unit templates define the classnames of units spawned by zones. It uses ArmA's class system, acting as a key/value store, that supports inheritance.
To be able to use it, you must include ```admiral\unit_templates.h``` file in your mission's ```description.ext``` file. To do this, Just copy ```#include admiral\unit_templates.h``` line into the ```description.ext``` file.

##Template Example

An example ```admiral\unit_templates.h``` file could look like this:

```c++
#include "admiral_defines.h"

class AdmiralUnitTemplates {
    class Base {
        side=SIDE_WEST;
        infantry[]={"Cow02", "Cow03", "Cow04", "Fin", "Goat", "Cock", "Pastor", "Rabbit", "Sheep", "WildBoar"};
        crewmen[]={"Cow02", "Cow03", "Cow04", "Fin", "Goat", "Cock", "Pastor", "Rabbit", "Sheep", "WildBoar"};
        pilots[]={};
        technical[]={"Ikarus"};
        armour[]={"Ikarus"};
    };

    class USMC_Woodland : Base {
        infantry[]={"classname1"};
        crewmen[]={"classname1"};
        pilots[]={"classname1"};
        technical[]={"classname1"};
        armour[]={"classname1"};
    };
};
```

##Template Explanation

You must put all your templates in the ```AdmiralUnitTemplates``` class. Template classnames are **case-sensitive**! To create a new template you must add the following fields to the class:

* **side:** This determines, which side the groups will be in. Values can be `SIDE_EAST`, `SIDE_WEST`, `SIDE_IND`, `SIDE_CIV`.
* **infantry:** This is an array of infantry classnames. These are the units that will be spawned in infantry groups with Patrol and Camp zones and inside buildings with CQC zones. To increase the spawning chance of a classname, simply add it more, than once.
* **crewmen:** This is an array of crewmen classnames. These are the units that will be spawned in armour groups with Patrol and Camp zones. To increase the spawning chance of a classname, simply add it more, than once.
* **pilots:** This is an array of pilot classnames. This field is not used currentlyso it can be left empty, or can be removed completly. To increase the spawning chance of a classname, simply add it more, than once.
* **technical:** This is an array of technical classnames. These are the units that will be spawned as the vehicle of a technical group with Patrol and Camp zones. To increase the spawning chance of a classname, simply add it more, than once.
* **armour:** This is an array of armour classnames. These are the units that will be spawned as the vehicle of a armour group with Patrol and Camp zones. To increase the spawning chance of a classname, simply add it more, than once.

As for the syntax, you must always end the class and it's field with a `;`. Array fields have `[]` at the end of their fieldname , and the elements are between `{}`. Elements must be separated by `,`, but the last element must not be followed by one.
