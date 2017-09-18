# Database Schema

### `users`
## users
column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
usernam       | string    | not null, indexed, unique
password_digest | string    | not null
session_token   | string    | not null, indexed, unique


### `questions`

### `answers`

### `comments`

### `topics`