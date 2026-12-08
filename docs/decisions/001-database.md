# Database Choice: PostgreSQL 


## Status 
- Accepted (8 Dec 2026)

## Context 

- WinBank needs a relational database instead of saving the whole state as one JSON blob (with a blob, only the last save wins, so changes from another device can be overwritten)
- I am the only developer, I am new to coding, and I only work on 1–2 PCs
- Whatever we pick has to work on the hosting platform too which is Supabase. 

## Options Considered

- SQLite 
    - **Setup effort**: Zero setup
    - Only one write can happen at a time. Some features are missing, like strict types and user permissions
    - Good for learning and small projects 
    - SQLite saves data in a file on the server's disk. On hosts like Render or Railway, that disk gets wiped (reset to a fresh copy) when the app redeploys or restarts, so our data would be lost.

- PostgreSQL
    - **Setup effort**: More setup: needs a place to host it, the server needs installing, and users and accounts need setting up
    - Good for real apps where many users read and write at once. Because the point of this project is to learn how to make a "proper" app, this is the more suitable option
    - Has stricter types, JSON columns, full-text search, row-level security 
    - Supabase runs the database separately (on its own servers) from our app, so the data stays safe (persists) when we redeploy.


## Decision 
- We use `PostgreSQL` 
- Main Reason:
    - It works well with Supabase and is more widely used in projects, so it is a great learning opportunity for me 
    - it has stricter types, JSON columns allow me to start with a proper setup and  understanding of the structure 
    - it run db seperately from out app, which allow us to reploy as many time as we want without additional code to save it, unlike SQLite where it would get wipe out. 
- Scope: Supabase is only used to host the PostgreSQL database. Our Express server handles authentication (sign-up, login, tokens), business logic and validation (e.g. awarding points) and the API routes the frontend calls. We don't use Supabase Auth or its auto-generated API because we want to learn to build those ourselves, and keep all the rules in one place (our server) instead of splitting them between Express and Supabase.



## Consequences
- More setup (mentioned in Options Considered)
- More complicated
- We accept this because we want to learn
