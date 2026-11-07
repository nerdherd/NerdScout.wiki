Each year, *FIRST* releases a new game for the *FIRST* Robotics Competition. This means that, for every season, NerdScout must be updated to accommodate the new rules and gameplay.

This page explains what each piece of a game update is. For the order to do things in, see the [New Season Checklist](./New-Season-Checklist).

## Creating a `Game` class
Inside of `games.py` is the `Game` superclass, which describes the season-specific functions and variables the rest of the app depends on. This includes the scoring functions along with all of the fields collected by scouts. For a new game, make a class that extends `Game` and implement everything in it. Each function's inputs and outputs are listed in its docstring.

Once implemented, change `game` in `app.py` to the new `Game` class. Then, look through `app.py` for function calls from `game`. These should be highlighted by Intellisense. Change their calls to your new arguments.

There are two other things you'll need to change in app.py for a new season. The route `/nerdpredict/playoffs/loadWorldsAlliances` still has the 2026 championship event key hardcoded (marked with a `TODO`). Change it if you ever make it to worlds. The test data generation function uses keys labeled with `2026test`, so you'll want to change that as well.

### `__init__` variables
- `keyDisplayNames`: A `dict` of the names statistics are shown under. The key is the name used in the database and the value is the display name, for example `"score": "Score Impact"`.
- `matches`: The MongoDB `matches` collection, passed into the initializer.
- `teams`: The MongoDB `teams` collection, passed into the initializer.
- `teamRankOptions`: A `dict` of everything a team can be ranked by. These should be numerical values, meaning they can be averaged or otherwise analyzed numerically. The key is the display name and the value is the database name plus `,0`, for example `"Score Impact": "score,0"`.
- `teamTableDisplayNames`: A `dict` of the fields shown in the team table. Same idea as above: these should be numerically analyzable datapoints. The key is the database name and the value is the display name, for example `"score": "Score Impact"`.
- `matchTableDisplayNames`: A `dict` of the fields shown in the match table, with the same format as `teamTableDisplayNames`.
- `cannedComments`: A list of the game's canned comments, as strings.
- `pitScout`: The pit scouting questions. See below.

#### `pitScout`
`pitScout` is a tuple of tuples of dicts. Each inner tuple is one card on the pit scouting page, and each dict is one question. Each question can have these keys:
- `text`: The question shown to the scout.
- `type`: Either `"text"` (free response) or `"select"` (a list of options).
- `id`: The id the answer is saved under. Make sure it's unique.
- `options` (select only): A tuple of `(label, value)` or `(label, value, onclick JS)` tuples, presented for select questions.
- `single` (select only): Only one option can be picked.
- `other` (select only): Adds an "Other" option with a text box.
- `optional`: The scout can leave it blank.
- `showIf`: Only show (and require) the question when an option is picked. Written as `"<questionId>-<optionValue>"`, or a list of those to show it if any are picked.
- `hidden`: Start the question hidden, so JavaScript can show it later.
- `onclick` (select only): Run each option's onclick JavaScript when it's clicked.

Answers are saved as `{id: "answer"}` for text questions, and `{id: {value: true/false, ..., "other": "text"}}` for select questions. Since the pit scout page and the CSV export (`/team/csv`) both read `game.pitScout`, changing it is all you need to do for them to update.

### Required methods
Every method in the `Game` superclass needs a real implementation. `app.py` calls some of them directly, and the rest are used by other `Game` methods. Look at `Rebuilt` for working examples.
- `calculateScore`: Totals a robot's score from its scouted values, minus fouls. Should be used by other scoring methods in the class. Change the arguments depending on how scores are calculated in the current game.
- `scoreRobotInMatch`: Takes one robot's scouting submission, scores it, and saves it to the database. `app.py` calls this when a scout submits and when generating test data. Change the arguments depending on how scores are calculated in the current game. The inputs here should match `submit.html`.
- `calculateScoreFromData`: Scores a robot from the match already saved in the database, optionally for a specific revision.
- `calculateAverageAllianceScore` and `calculateMinMaxAllianceScore`: Predict the result of an alliance of three teams. These are used by the alliance prediction pages.
- `getAllStats`: Returns every stat for every scoring category for one team. Used by the team page.
- `calculateAllianceFromMatches`: Combines three teams' results from specific matches to predict an alliance. It takes a `jsonSerializable` flag for making the result safe to JSON-encode. `app.py` doesn't currently call it, but it's still part of the `Game` interface.
- `calculateStatMatrix`, `calculateStatMatrices`, and `getMaximumsForStatMatrix`: Build the stat matrix shown on team pages. Each value is scaled from 0 to 1, where 1 is the highest across all teams. `app.py` calls `calculateStatMatrices` to get every team at once, and falls back to `calculateStatMatrix` for a single team. `calculateStatMatrices` caches its result in `cache/statMatrixCache`, so `scoreRobotInMatch` needs to clear that cache whenever it saves new data.

## Game specific pages and functions
The match pages (`templates/match/match.html` and `templates/match/submit.html`) along with `templates/team/pitScout.html` are game specific.

- `submit.html` needs reworking, and so does `static/javascript/submit.js`, so that it matches the new game and submits the new game's data in the format your `scoreRobotInMatch` expects.
- `match.html` needs reworking for the new game's data, both from the MongoDB database and from The Blue Alliance.
- `pitScout.html` mostly reads from `game.pitScout`, though you may need to add javascript for more complex behavior.

You'll likely also want new images for the match display, and a few of the old ones are probably worth deleting. The images used by the match page live in `static/images`, in folders like `rebuiltMatchDisplay`, which includes a single field image for each alliance color.

The Blue Alliance and Statbotics both return game specific data (`scoreBreakdown` and `predictionData` in the [database](./Database-Structure)). Field names change every year, so anything in `database.py` or `games.py` that reads them will need updating too.
