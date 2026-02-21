MongoDB databases are sets of "collections" of "documents". Each JSON-like document represents one object, like a match or account. Listed are the collections NerdScout creates in the `NerdScout` database.

## `accounts`
Stores all user accounts.
- `username`: The account's username
- `passwordHash`: The account's hashed password
- `approved`: If the account is approved and can log in
- `admin`: If the account is an admin and can access admin-only pages
- `dbAdmin` (optional): If the account can access dbAdmin functions, like NerdPredict payouts.

## `matches`
Stores each match.

## `teams`
Stores each team.