| column_name     | data_type | details                   |
|-----------------|-----------|---------------------------|
| id              | int       | primary key, not_null     |
| email           | string    | unique, indexed, not_null |
| username        | string    | unique, indexed, not_null |
| password_digest | string    | not_null                  |
| session_token   | string    | unique, not_null          |
| first_name      | string    | not_null                  |
| last_name       | string    | not_null                  |
| created_at      | datetime  | not_null                  |
| updated_at      | datetime  | not_null                  |


