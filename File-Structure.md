## `app.py`
The main app file, loaded by the WSGI web server. Contains the front-end handlers.

## `constants.py`
Contains all constants and common calculations.

## `database.py`
Contains all functions that contact the database.

## `auth.py`
Contains functions relating to accounts.

## `games.py`
Contains the `Game` superclass and classes for each year's game.

## `/templates`
Contains all Jinja HTML templates, split into subfolders by area:
- `auth`: Login, account creation, and account management pages.
- `match`: Match selection, match results, and the scouting submission page. Also holds `schedule`, for adding and updating the match schedule.
- `predict`: NerdPredict pages.
- `strategy`: Admin-only strategy pages, like team and match tables.
- `team`: Team selection, team pages, pit scouting, and image uploads.

Shared pieces like `base.html` and `backButton.html` sit at the top level.

## `/static`
Contains static files, like images, CSS, and JS.

## `/secrets`
Contains server-side authentication, like API keys. Read `/secrets/README.md` for more info.

## `/cache`
Stores plaintext files created by the server for caching purposes. Read `/cache/README.md` for more info.
