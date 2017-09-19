# Database Schema

### `users`

column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
username        | string    | not null
email           | email     | not null, unique, indexed
image_url       | string    | 
password_digest | string    | not null
session_token   | string    | not null, indexed, unique
created_at      | datetime  | not null
updated_at      | datetime  | not null

### `questions`

column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
body            | text      | not null, unique
user_id         | string    | not null, indexed, foreign key
topic           | string    | not null
created_at      | datetime  | not null
updated_at      | datetime  | not null
+ `user_id` references `users`

### `answers`

column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
body            | text      | not null
user_id         | integer   | not null, foreign key
question_id     | integer   | not null, foreign key
created_at      | datetime  | not null
updated_at      | datetime  | not null
+ `user_id` references `users`
+ `question_id` references `questions`
 
### `comments`

column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
body            | text      | not null
user_id         | integer   | not null, foreign key
answer_id       | integer   | not null, foreign key
created_at      | datetime  | not null
updated_at      | datetime  | not null
+ `user_id` references `users`
+ `answer_id` references `answers`

### `topics`

column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
name            | string    | not null

### `followed topics`

column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
user_id         | integer   | not null
topic_id        | integer   | not null
+ `user_id` references `users`
+ `topic_id` references `topics`