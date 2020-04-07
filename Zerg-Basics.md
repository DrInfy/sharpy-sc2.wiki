[Zerg specific acts](../tree/master/sharpy/plans/acts/zerg)

[Zerg specific tactics](../tree/master/sharpy/plans/tactics/zerg)

Use `ZergUnit` to produce new units. `MorphRavager` morphs Roaches to Ravagers.

`SpreadCreep` for a simple creep spread, requires enough queens for them to have energy 

`InjectLarva` For injecting larva. Requires free Queens.

## Vs Terran flying buildings
Use `CounterTerranTie` as buildorder wrapper to prevent Terran bots from flying away with their buildings and stalling the game.

```py
final_build_order = CounterTerranTie([build_order])
plan = BuildOrder([
    CounterTerranTie([build_order])
    tactics
])
```

## Common Upgrades

```py
ActTech(UpgradeId.ZERGLINGMOVEMENTSPEED, UnitTypeId.SPAWNINGPOOL)  # Zergling speed
ActTech(UpgradeId.ZERGLINGATTACKSPEED, UnitTypeId.SPAWNINGPOOL)  # Zergling attack speed
ActTech(UpgradeId.GLIALRECONSTITUTION, UnitTypeId.ROACHWARREN)  # Roach speed

ActTech(UpgradeId.ZERGMISSILEWEAPONSLEVEL1, UnitTypeId.EVOLUTIONCHAMBER)
ActTech(UpgradeId.ZERGMISSILEWEAPONSLEVEL2, UnitTypeId.EVOLUTIONCHAMBER)
ActTech(UpgradeId.ZERGMISSILEWEAPONSLEVEL3, UnitTypeId.EVOLUTIONCHAMBER)
ActTech(UpgradeId.ZERGGROUNDARMORSLEVEL1, UnitTypeId.EVOLUTIONCHAMBER)
ActTech(UpgradeId.ZERGGROUNDARMORSLEVEL2, UnitTypeId.EVOLUTIONCHAMBER)
ActTech(UpgradeId.ZERGGROUNDARMORSLEVEL3, UnitTypeId.EVOLUTIONCHAMBER)
ActTech(UpgradeId.ZERGMELEEWEAPONSLEVEL1, UnitTypeId.EVOLUTIONCHAMBER)
ActTech(UpgradeId.ZERGMELEEWEAPONSLEVEL2, UnitTypeId.EVOLUTIONCHAMBER)
ActTech(UpgradeId.ZERGMELEEWEAPONSLEVEL3, UnitTypeId.EVOLUTIONCHAMBER)

ActTech(UpgradeId.RESEARCH_GROOVEDSPINES, UnitTypeId.HYDRALISKDEN)
ActTech(UpgradeId.RESEARCH_MUSCULARAUGMENTS, UnitTypeId.HYDRALISKDEN)

ActTech(UpgradeId.CHITINOUSPLATING, UnitTypeId.ULTRALISKCAVERN)  # Ultralisk armor
ActTech(UpgradeId.ANABOLICSYNTHESIS, UnitTypeId.ULTRALISKCAVERN)  # Ultralisk speed
```