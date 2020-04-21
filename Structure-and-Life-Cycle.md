![life cycle](https://github.com/DrInfy/sharpy-sc2/blob/develop/docs/life-cycle.png)
## Structure
Sharpy bots are split between 4 major parts.
- `KnowledgeBot` is the entry point for all bots and it inherits `sc2.BotAI` object from python-sc2 and contains all the information the python-sc2 API gives the bot
- `Knowledge` is a container for the derivative data and information within the bot that's handled by sharpy
- `Managers` function inside `Knowledge` to gather data and information about the parsed game state
- `Plans` should contain the logic for telling your units what to do