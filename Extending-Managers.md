In order to customize managers, override `configure_managers` method in `KnowledgeBot`.

# Replacing managers
```py
class MyDataManager(DataManager):
    """ Simple replacement to data manager"""
    def select_build(self, available_builds: List[str]) -> str:
        if len(available_builds) == 1:
            return available_builds[0]
        assert len(available_builds) > 1
        
        last = self.last_result
        if last is not None and last.build_used in available_builds:
            if last.result > 0:
                return last
            available_builds.remove(last)

        return available_builds[randint(0, len(available_builds) - 1)]

```

# New managers
```py

```