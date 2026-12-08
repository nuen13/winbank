# Database Choice: PostgreSQL 


## Status 
- accepted

## Context 
- We need a proper relational database for the app, because the prototype's state is saved as one JSOn blob so the last save wins adn it changes from another devices 

## Decision 
- Postgres
## Notes
- SQLite 
    - Zero set up
    - Only one write can happen at a time. Some fts are missing, like strict type and user permission
    - Good for learning and small project 

- PostgreSQL
    - Good for real app where many user read and write at once: cuz the point of this project is to learn how to make an "proper" app this is a more suitable option
    - more setup, but since we going to use Supabase -> which has postgres underneath 
    - has more strict types, JSON columns, full-text search, row-level security 