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
| Name | Type | Constraint |
| --- | --- | --- |
| id | integer | not null |
| body | text | not null |
| user_id | integer | not null |
| question_id | integer | not null |

### answers
| Name | Type | Constraint |
| --- | --- | --- |
| id | integer | not null |
| body | text | not null |
| user_id | integer | not null |
| question_id | integer | not null |

### comments
| Name | Type | Constraint |
| --- | --- | --- |
| id | integer | not null |
| body | text | not null |
| user_id | integer | not null |

### questions_comments
| Name | Type | Constraint |
| --- | --- | --- |
| id | integer | not null |
| comment_id | integer | not null |
| question_id | integer | not null |

### answers_comments
| Name | Type | Constraint |
| --- | --- | --- |
| id | integer | not null |
| comment_id | integer | not null |
| answer_id | integer | not null |

### tags
| Name | Type | Constraint |
| --- | --- | --- |
| id | integer | not null |
| name | text | not null |

### taggings
| Name | Type | Constraint |
| --- | --- | --- |
| id | integer | not null |
| tag_id | integer | not null |
| question_id | integer | not null |