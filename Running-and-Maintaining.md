With a web app like NerdScout comes running a server to serve it. This document lists the practices I, Anthony Wheeler, use for running NerdScout for competition.

## The NerdScout Server

Personally, I use [PythonAnywhere](https://www.pythonanywhere.com) for hosting NerdScout's python server. This is mainly because AWS or other hosting solutions are a bit complicated and have more variable pricing. Regardless of how you are hosting NerdScout, you need a host which runs a WSGI server and will run `app.py`, and also is able to send requests out to your MongoDB server.

## MongoDB Server Hosting

Due to MongoDB's Server Side Public License, your only managed hosting option for MongoDB is from MongoDB Inc. through their MongoDB Atlas service. MongoDB Atlas offers a free tier, which as of June 2026 I use for NerdScout. For higher performance, I would probably get MongoDB Atlas Flex, which starts at $0.011 per hour or about $8 per month if you stay under 100 operations per second (which I doubt NerdScout would reach). You could also run MongoDB community edition on a local machine or on a cloud provider.

## Managing Users

Your first account must be approved directly through the database. After making an account through the NerdScout interface, open MongoDB Compass, connect to your database, and approve your account. Accounts must also be flagged as admins directly in the database. Do this for users you trust to approve and unapprove others, and for anyone who needs to access the `strategy` pages. The other permission level is `dbAdmin`. Simply add `dbAdmin: true` to a user to give them this permission. `dbAdmin` lets users pull results from The Blue Alliance on match pages and pay out NerdPredict Pickems. 

Users with admin can approve and unapprove users at `/manageUsers`.