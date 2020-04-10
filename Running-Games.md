In order to run games, run
```
python run_custom.py -map <MapName> -p1 <bot> -p2 <opponent>
```

Sharpy can start games against in game AI, other sharpy bots and against ladder bots. It's also possible to play real time games as human against bots. Bot names can have arguments and the parameters are separated by ".". `ai.random.veryhard` would be ingame ai, random race with very hard difficulty.

Use following to get full list of arguments and list of bots and maps with
```
python run_custom.py -h
```

Ladderbots can be added to `./Bots` Folder, with each ladder bot having their own folder named after the bot. Ladderbot names in run_custom are case sensitive.

in run_custom games you can overwrite your release settings by having a config file in `config-local.ini` that overwrites the defaults ladder settings. config-local.ini is useful for debugging issues.