Side relations determine if the different ArmA sides are friendly or hostile to each other. Admiral uses these relations for different things, like caching, reinforcing and force firing CQC units.

### Default relations
* BLUFOR is friendly towards INDFOR and CIVILIAN
* BLUFOR is hostile towards OPFOR
* OPFOR is friendly towards CIVILIAN
* OPFOR is hostile towards BLUFOR and INDFOR
* INDFOR is friendly towards BLUFOR
* INDFOR is hostile towards OPFOR
* CIVILIAN is friendly towards BLUFOR, OPFOR and INDFOR

### Changing default relations
To change the default side relations you must include `sideRelations[]` in the `admiral.h` file inside your mission.
For example if you want to make INDFOR hostile towards BLUFOR you would do this:
```
    sideRelations[] = {
        {"west", "resistance", "enemy"},
        {"resistance", "west", "enemy"}
    };
```

Defaults available here [admiral.h](https://github.com/kami-/admiral/blob/master/admiral/admiral.h#L9-L16)

Do we need the below still Kami? 
---

`[SIDE_WEST, SIDE_IND] call adm_api_setEnemy;` makes BLUFOR hostile towards INDFOR
and
`[SIDE_IND, SIDE_WEST] call adm_api_setEnemy;` makes INDFOR hostile towards BLUFOR.

`[SIDE_EAST, SIDE_IND] call adm_api_setFriend;` makes OPFOR friendly towards INDFOR
and
`[SIDE_IND, SIDE_EAST] call adm_api_setFriend;` makes INDFOR friendly towards OPFOR.

Do not use the ArmA side names, instead always use `SIDE_WEST`, `SIDE_EAST`, `SIDE_IND`, `SIDE_CIV`.

Side relations can be changed during mission, but be aware that it will **ONLY** have effect for the newly spawned groups.