Each year, *FIRST* releases a new game for the *FIRST* Robotics Competition. This means that, for every season, NerdScout must be updated to accommodate the new rules and gameplay.

## Creating a `Game` class
Inside of `games.py` is the `Game` superclass, which has all of the major game-specific functions and variables. This includes the scoring functions along with all of the fields collected by scouts. For a new game, create a class which extends `Game` and implement all of the functions within `Game`. Each function has its own outputs listed in their respective docstring. The `_init_` constructor function creates several variables listed below. 

Once implemented, change `game` in `app.py` to the new `Game` class. Then, look through `app.py` for function calls from `game`. These should be highlighted by Intellisense. Change their calls to your new arguments.

### `_init_` variables
- `keyDisplayNames`: A `dict` listing the names statistics should be displayed by. The key is the name used in the database and the value is the display name. For example, `"score": "Score Impact"`.
- `matches`: The MongoDB `matches` collection, should be passed in.
- `teams`: The MongoDB `teams` collection, should be passed in.
- `teamRankOptions`: A `dict` listing all of the options a team can be ranked by. These should be all of the datapoints which can be averaged or otherwise numerically analyzed. The key is the display name and the value is the name used in the database plus `,0`. For example, `"Score Impact": "score,0"`
- `teamTableDisplayNames`: A `dict` listing all of the fields shown in the team table. These should be all of the datapoints which can be averaged or otherwise numerically analyzed. The key is the name used in the database and the value is the display name. For example, `"score": "Score Impact"`.
- `matchTableDisplayNames`: A `dict` listing all of the fields shown in the match table. These should be all of the datapoints which can be averaged or otherwise numerically analyzed. The key is the name used in the database and the value is the display name. For example, `"score": "Score Impact"`.
- `cannedComments`: A list of the game's canned comments as strings. 
- `pitScoutAutoCapabilities` and `pitScoutTeleCapabilities`: A `tuple` of `tuple`s with all of the auto and tele-op capabilities listed in pit scouting. `pitScoutClimbCapabilities` was also used in 2026, but is not included in the `Game` superclass. Formatted such that each inner `tuple` has a display name first then the id used for the checkbox. For example, `("Move over bump", "auto-bump")`

## Game specific pages and functions
The match pages (`match.html` and `submit.html`) along with `pitScout.html` are game specific. For `submit.html` and `pitScout.html`, some javascript reworking will be required to submit the new information. `match.html` will need to be reworked for the new game's data, both from the MongoDB database and from The Blue Alliance.