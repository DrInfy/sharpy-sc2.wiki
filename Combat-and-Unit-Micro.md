## Combat Micro
`GroupCombatManager` handles how units micro during combat. Combat micro is managed in the following 5 phases:

***
### Base implementation, that could be modified and adjusted by the user:

* `Unit type` inside a `group` and `unit micro`: [generic_micro.py ](https://github.com/DrInfy/sharpy-sc2/blob/develop/sharpy/managers/combat2/generic_micro.py )

* `Group handling`: [default_micro_methods.py#L30](https://github.com/DrInfy/sharpy-sc2/blob/5707ab55460ccfc7e872f73fb42bf5d5118668c7/sharpy/managers/combat2/default_micro_methods.py#L30)


***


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