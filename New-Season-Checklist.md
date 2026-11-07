This is a reference for the relative order of when you should do things when updating for a new game. In general, it's arranged so scouts can enter data as early as possible, with the rest of the functionality coming afterward. You don't need to follow this exactly, but it's helpful as a checklist.

If you only finish the data entry and submission portions, the strategy team can just export the data as a csv file from the table pages for analysis.

[Updating for a New Game](./Updating-for-a-New-Game) explains each piece in more detail, including what every `Game` method and variable does.

Until the later phases are done, pages that call a `Game` method you haven't written yet will throw errors.

## Phase 0: Prep
- [ ] Make sure a release exists for the previous season's final version. Make one if there isn't.

## Phase 1: Match scouting
This is the most important phase. Focus most of your effort on this section before moving on.

**Backend**
- [ ] Create a new subclass of `Game` in `games.py`, and change `game = ...` near the top of `app.py` to use it. You can stub out the `__init__` values you don't need yet.
- [ ] Write `calculateScore` and `scoreRobotInMatch`, so a submission is scored and saved to the database. Reference the game manual for how exactly a score is calculated. Have `scoreRobotInMatch` clear the `statMatrixCache` file when it saves.
- [ ] Update the test data generator in `app.py` (the `/createTestMatches` route) so its call to `scoreRobotInMatch` uses your new arguments and generates sensible random values. Also change its `2026test` keys.
- [ ] Run the app in debug mode and go to `/createTestMatches` to create fake teams and matches with random data.
- [ ] Check the generated data directly in the database. Open MongoDB Compass (or another MongoDB viewer), connect to your database, and look at the matches in the `matches` collection under `results`. Make sure every field is there, has the right type, and the scores are what you'd expect from the values.
- [ ] Fill in `matchTableDisplayNames` and `teamTableDisplayNames`. The table pages are built using the values in these lists, and they are necessary to export the data as CSV. Add these early so that, if you run out of time to build the data analysis, the strategy and scouting teams can still work from the CSV. Check `/strategy/matchTable` and `/strategy/teamtable` with the generated data, and try downloading the CSVs.

**Submission page**
- [ ] Fill in `cannedComments`, which the submit page uses.
- [ ] Rework `templates/match/submit.html` and `static/javascript/submit.js`. The JSON that `submitData` sends has to match the arguments of `scoreRobotInMatch`. The images are part of this page's design, like the field image for marking where the robot started or the climb level icons, so make or replace them as you build it. For Rebuilt they live in `static/images/rebuiltMatchDisplay`. Delete the old game's images you no longer use.
- [ ] Do a test submission or two through the page itself, with values you can easily recognize.
- [ ] Check those submissions in the database the same way as before, and in `/strategy/matchTable`. Make sure it matches what you entered.
- [ ] Make the page look good. Try your best to make the scouting experience as smooth as possible. For instance, arrange inputs in the order they happen chronologically, separate the different sections of the game, keep inputs big and clear, etc. Design it mobile first, since most scouting is done on phones.

## Phase 2: Pit scouting
- [ ] Write the `pitScout` questions in your `Game` class. Many of the questions will carry over from last year. Consult the strategy team for what questions they actually want, because they are the ones who will be using that data.
- [ ] Look over `templates/team/pitScout.html`. You may need to add some Javascript for more complex behavior (e.g. functions for the onclick, more complex inputs, etc).
- [ ] Test the pit scout page. Put some random data in and make sure the database, the team page, and the exported pit scout CSV all match.

## Phase 3: Viewing results
- [ ] Rework the data section of `templates/match/match.html`, inside the Jinja loops, so people can see what was scouted for each robot. This page reuses many of the images from the submit page.
- [ ] Check how `database.py` reads the Blue Alliance's `scoreBreakdown`. The field names change every game, so official results won't display correctly until this is updated.
- [ ] Write `calculateScoreFromData`.

## Phase 4: Analysis
- [ ] Fill in the rest of the display name dictionaries (`keyDisplayNames`, `teamRankOptions`).
- [ ] Write `getAllStats` for the team page.
- [ ] Write `calculateAverageAllianceScore`, `calculateMinMaxAllianceScore`, and `calculateAllianceFromMatches` for the alliance prediction pages.
- [ ] Write the stat matrix functions: `calculateStatMatrix`, `calculateStatMatrices`, and `getMaximumsForStatMatrix`.
- [ ] Check how `database.py` reads Statbotics predictions (`predictionData`). These fields change each year as well.

## Phase 5: Feedback and wrap up
- [ ] Get feedback from the people who use the app. Have a few scouts try the submit page and ask what was confusing, slow, or easy to get wrong while watching a match. Have the scouting/strategy team look through the match, team, and table pages and ask what's hard to read or missing. Then rework the frontend based on what they say. Do this several times throughout the season, probably after every competition, in case new issues come up.
- [ ] Make a presentation on how to use the app. Include information to tell the new members why scouting is important. Give this presentation sometime before the first competition.
- [ ] Update this wiki. Fix anything that was out of date or confusing while you worked through it, so the next team has an easier time.
