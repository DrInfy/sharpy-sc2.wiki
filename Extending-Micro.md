The micro for sharpy can be extended in two ways. You can either replace the defaults or create a new temporarily used micro for certain component(s).

## Replacing Default Unit Micro for Unit Type
Default micro can be found in `knowledge.combat_manager.default_rules`. All Micro classes should inherit `MicroStep` and because `MicroStep` is a `Component` it requires `await component.start(knowledge)`. It is highly recommended that all default unit micros are initiated during `KnowledgeBot.configure_managers`.

```py
class MyLingMicro(MicroStep):
    def group_solve_combat(self, units: Units, current_command: Action) -> Action:
        pass # Your implementation here
        
    def unit_solve_combat(self, unit: Unit, current_command: Action) -> Action:
        pass # Your implementation here
        
class MyLingBot(KnowledgeBot):
    def __init__(self):
        super().__init__("My Ling Bot")

    def configure_managers(self) -> Optional[List[ManagerBase]]:
        self.knowledge.combat_manager.default_rules.unit_micros[UnitTypeId.ZERGLING] = MyLingMicro()
        return None  # No new managers
```

## Using Custom Micro in an Act

```py

```
## Replacing Default Methods