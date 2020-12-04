The big difference between `KnowledgeBot` before 2.0 version and after 2.0 version is that `Knowledge` now hardly contains any functionality and is there to just hold the managers that do the actual work.

- Things like `self.zone_manager` and `self.roles` are in `KnowledgeBot` instead of `Knowledge`.
- `Knowledge` no longer contains `self.known_enemy_units` and you should instead use the similar names in `BotAI` instead: [python-sc2 instructions](https://burnysc2.github.io/python-sc2/docs/text_files/introduction.html#available-information-in-the-game)