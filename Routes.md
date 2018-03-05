## Frontend Routes
+ `/login`
+ `/signup`
+ `/index`
+ `/questions/new`
+ `/questions/:question_id`
+ `/questions/:question_id/edit`

## API Endpoints

### `users`
+ `GET /api/users`
+ `POST /api/users`

### `session`
+ `GET /api/session`
+ `POST /api/session`
+ `DELETE /api/session`

### `questions`
+ `GET /api/questions`
+ `POST /api/questions`
+ `GET /api/question/:question_id`
+ `PATCH /api/question/:question_id`
+ `DELETE /api/question/:question_id`

### `answers`
+ `POST /api/answers`
+ `PATCH /api/answer/:answer_id`
+ `DELETE /api/answer/:answer_id`

### `comments`
+ `POST /api/questions/:question_id/`
+ `PATCH /api/question/:question_id/:comment_id`
+ `DELETE /api/question/:question_id/:comment_id`

### `tags`
+ `POST /api/tags`