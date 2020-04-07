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
ActTech(UpgradeId.ZERGLINGMOVEMENTSPEED)  # Zergling speed
ActTech(UpgradeId.ZERGLINGATTACKSPEED)  # Zergling attack speed
ActTech(UpgradeId.GLIALRECONSTITUTION)  # Roach speed

ActTech(UpgradeId.ZERGMISSILEWEAPONSLEVEL1)
ActTech(UpgradeId.ZERGMISSILEWEAPONSLEVEL2)
ActTech(UpgradeId.ZERGMISSILEWEAPONSLEVEL3)

ActTech(UpgradeId.ZERGGROUNDARMORSLEVEL1)
ActTech(UpgradeId.ZERGGROUNDARMORSLEVEL2)
ActTech(UpgradeId.ZERGGROUNDARMORSLEVEL3)

ActTech(UpgradeId.ZERGMELEEWEAPONSLEVEL1)
ActTech(UpgradeId.ZERGMELEEWEAPONSLEVEL2)
ActTech(UpgradeId.ZERGMELEEWEAPONSLEVEL3)

# Hydralisk upgrades
ActTech(UpgradeId.RESEARCH_GROOVEDSPINES,
ActTech(UpgradeId.RESEARCH_MUSCULARAUGMENTS)

ActTech(UpgradeId.CHITINOUSPLATING)  # Ultralisk armor
ActTech(UpgradeId.ANABOLICSYNTHESIS)  # Ultralisk speed
```