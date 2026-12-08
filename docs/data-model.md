# WinBank Data Model

## Status
Proposed (08-Dec-2026)

## Overview
- this model replaces the existing JSON blob
- db for wins, rewards, user
- keep dares for future sprints

## Tables


### ``users`` 
- id (uuid) - PK 
- email (text) - UNIQUE, NN
- display_name (text)
- created_at (timestamptz)

### ``login_codes``
- id (uuid) - PK 
- email (text) - NN 
- code_hash (text) - NN 
- expires_at (timestamptz) - NN
- used_at (timestamptz)
- attempts (int) - NN, def: 0

### ``wins``
- id (uuid) - PK
- user_id (uuid) - FK (users.id), NN
- name (text) - NN
- description (text)
- points (int) - NN, > 0
- repeat (bool) - NN, def: true
- days (smallint[])
- archived_at (timestamptz)
- created_at (timestamptz) - NN


### ``rewards``
- id (uuid) - PK
- user_id (uuid) - FK (users.id), NN
- name (text) - NN
- description (text)
- price_cents (int)
- cost (int) - NN, > 0
- archived_at (timestamptz)
- created_at (timestamptz) - NN


### ``claims``
- id (uuid) - PK
- reward_id (uuid) - FK (rewards.id), NN
- cost (int) - NN
- claimed_at (timestamptz) - NN

### ``win_logs``
- id (uuid) - PK
- win_id (uuid) - FK (wins.id), NN 
- points (int) - NN 
- log_date (date) - NN
- created_at (timestamptz) - NN


## Relationships
- One user has many wins. Each win belongs to one user (`wins.user_id`).
- One win has many ticks. Each tick in `win_logs` belongs to one win (`win_logs.win_id`). A tick's owner is found through its win.
- One user has many rewards. Each reward belongs to one user (`rewards.user_id`).
- One reward can be claimed many times. Each claim belongs to one reward (`claims.reward_id`). A claim's owner is found through its reward.
- `login_codes` is not linked to `users` by a key. It matches on `email`, because at sign-up the user doesn't exist yet.
- Wins and rewards are never really deleted, only hidden with `archived_at`, so ticks and claims never point at a missing row.
- Later: one user has many dares (`dares.user_id`).

## Diagram (ERD)

```mermaid
erDiagram
    USERS ||--o{ WINS : owns
    USERS ||--o{ REWARDS : owns
    USERS ||--o{ DARES : "owns (later)"
    WINS ||--o{ WIN_LOGS : "ticked as"
    REWARDS ||--o{ CLAIMS : "claimed as"
```

## Design questions

### 1. If I change a win from 10 to 20 points, what happens to the points I already earned from it?
- stay 10 pts, change only apply for future win 

### 2. Do we store the balance, or calculate it? Why?
- calculate it, doing this allow the balance to only be depend on win_logs and claims as the only truth -> balance cant driff away 
    - if u stored it as number, every tick, and untick has to change 2 things: add row and update number. If they failed -> the number and history would disagreed, and u wouldnt know which one to trust

### 3. How do we know which day a tick belongs to?
- device clock, since this is build for me i'd trust my own, also for simplicity as well
    - risk: if phone date is wrong -> tick lands the wrong ways 

## Walkthrough: one day of usage
- Sign up → add a row to `login_codes` (email + hashed code). When the right code is entered, set its `used_at` and add a row to `users` (if this email is new).
- Log in → same as sign up, but the `users` row already exists, so only `login_codes` changes.
- Create a win → add a row to `wins` with my `user_id`.
- Tick a win → add a row to `win_logs` with the `win_id`, a copy of the win's current `points`, and today's `log_date` (sent by the phone, see design question 3).
- Untick it → see "Open questions" (delete that `win_logs` row, or add a reversal row).
- Change a win's points → update `wins.points`. Old `win_logs` rows keep their copied points.
- Add a reward → add a row to `rewards` with my `user_id`.
- Claim it → check the calculated balance is enough, then add a row to `claims` with the `reward_id` and a copy of the reward's `cost`.
- Delete a win that has ticks → set `wins.archived_at`. The row stays, so its `win_logs` still make sense and the balance doesn't change.
- See my balance → nothing is written. It's calculated: all `win_logs.points` − all `claims.cost`, for my wins and rewards.

## Open questions / Later
- dares table
- Untick: delete the `win_logs` row, or add a reversal row with negative points? Leaning towards the reversal row, like a real bank: nothing is erased, so the history shows what happened and when. If we choose it, `win_logs.points` must allow negative numbers, and "is this win ticked today?" has to add up the rows for that win and day. 