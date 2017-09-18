# Routes
## API Endpoints

### `users`
+ `POST api/users` - Sign Up

### `session`
+ `POST api/session` - Sign In
+ `DELETE api/session` - Sign Out

### `questions`
+ `GET api/questions` - Index view of questions
+ `POST api/questions` - Create a question
+ `POST api/questions/id` - Show view of a question
+ `PATCH api/questions/id` - Edit a question
+ `DELETE api/questions/id` - Delete a question

### `answers`
+ `GET api/questions/id/answers` - Index view of all answers for a question
+ `POST api/questions/id/answers` - Create an answer
+ `GET api/questions/id/answers/answer_id` - Show view of an answer
+ `PATCH api/questions/id/answers/answer_id` - Edit an answer
+ `DELETE api/questions/id/answers/answer_id` - Delete an answer

### `comments`
+ `POST api/questions/id/answers/answer_id/comments` - Create a comment
+ `PATCH api/questions/id/answers/answer_id/comments/comment_id` - Edit a comment
+ `DELETE api/questions/id/answers/answer_id/comments/comment_id` - Delete a comment

### `topics`
+ `POST api/topics` - Create a topic

## Frontend Routes

+ `/` - Homepage (curated by followed topics)
+ `/signup`
+ `/login`
+ `/users/id` - User profile (and Answer index)
+ `/users/id/questions` - Question index
+ `/users/id/topics` - Topic index (followed by user)
+ `/questions/new` - Create new question
+ `/questions/id/edit` - Edit a question


