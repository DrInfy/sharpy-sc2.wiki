## Roles

All friendly workers and combat units have a single role in Sharpy at all times.

Roles are defined in [UnitTask](../blob/master/sharpy/managers/roles/unit_task.py).

* Idle
   * Unit doesn't have an assigned task
* Building
    * Worker is either building (terran), trying to build, or moving to build a new building
* Gathering
    * Worker is gathering minerals or vespene gas. Workers that are worker drilling don't count here.
* Scouting
    * Unit has been assigned for scouting enemy units / buildings. Will never be reassigned.
* Moving = 4 
    * Unit is moving to a position, i.e. gather point. Can be assigned to defend instead.
* Fighting = 5 
    * Unit is fighting against enemy somewhere. Can be assigned to defend instead.
* Defending = 6 
    * Unit is defending a zone / something 
* Attacking = 7 
    * Unit is attacking enemy base. Can be assigned to defend instead.
* Reserved = 8
    * Reserved for some unknown purpose, i.e. gate keeper for Protoss. Will never be reassigned.
* Hallucination = 9 
    * Not a real unit.

## Combat Micro
`GroupCombatManager` handles how units micro during combat. Combat micro is managed in the following 5 phases:
![combat micro phases](https://github.com/DrInfy/sharpy-sc2/blob/develop/docs/combat-micro-phases.png)

Before assigning units to combat, you should set their role to what your bot is trying to do with them.

```py
# Add units to combat manager
self.combat.add_unit(unit)

# Order the units in combat manager to do something.
self.combat.execute(self.knowledge.gather_point, MoveType.Assault)
# Unit list in combat manager is automatically cleared.
```

Combat manager attempts to group units and first tries to combine groups of units together and then move units by their types and finally micro the units individually based on their micro type.