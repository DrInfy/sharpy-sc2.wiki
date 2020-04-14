[Zerg specific acts](../tree/master/sharpy/plans/acts/zerg)

[Zerg specific tactics](../tree/master/sharpy/plans/tactics/zerg)

Use `ZergUnit` to produce all new units and it will also morph units automatically if the desired unit is a unit that should be morphed. It is recommended to use `ZergUnit` for all units for zerg, but `MorphRavager` morphs Roaches to Ravagers and other morph classes are also available.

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
ActTech(UpgradeId.EVOLVEGROOVEDSPINES)  # Hydralisk range
ActTech(UpgradeId.EVOLVEMUSCULARAUGMENTS)  # Hydralisk speed

ActTech(UpgradeId.CHITINOUSPLATING)  # Ultralisk armor
ActTech(UpgradeId.ANABOLICSYNTHESIS)  # Ultralisk speed
```

## Extractor Trick (at 14 supply)

```py
extractor_trick = SequentialList(
    Step(
        RequiredSupply(14),
        StepBuildGas(1),
        skip=RequiredUnitExists(
            UnitTypeId.EXTRACTOR, include_killed=True, include_pending=True
        ),
    ),
    Step(
        RequiredUnitExists(
            UnitTypeId.EXTRACTOR,
            1,
            include_pending=True,
            include_not_ready=True,
        ),
        ZergUnit(UnitTypeId.DRONE, to_count=14),
    ),
    # SequentialList will take care of making sure the drone was made
    Step(
        RequiredUnitExists(UnitTypeId.EXTRACTOR),
        CancelBuilding(UnitTypeId.EXTRACTOR, to_count=0),
        skip=RequiredUnitExists(
            UnitTypeId.EXTRACTOR,
            1,
            include_killed=True,
            include_not_ready=False,
        ),
    ),
)
```

Example usage:

```py
opening = SequentialList(
    Step(None, ZergUnit(UnitTypeId.DRONE, to_count=14, only_once=True)),
    Step(
        RequiredSupply(14),
        extractor_trick,
        skip=RequiredUnitExists(
            UnitTypeId.EXTRACTOR,
            1,
            include_killed=True,
            include_not_ready=False,
        ),
    ),
    ActExpand(2),
)
```