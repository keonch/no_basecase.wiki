### users
| Name | Type | Constraint |
| --- | --- | --- |
| id | integer | not null |
| email | string | not null |
| password_digest | string | not null |
| session_token | string | not null |

### questions
| Name | Type | Constraint |
| --- | --- | --- |
| id | integer | not null |
| title | string | not null |
| body | text | not null |
| views | integer | not null |
| user_id | integer | not null |

### answers
* body
* votes
* user_id

### comments
* body
* votes
* user_id

### questions_comments
* comment_id
* question_id

### answers_comments
* comment_id
* answer_id

### questions_answers
* question_id
* answer_id

### tags
* name

### taggings
* question_id
* tag_id