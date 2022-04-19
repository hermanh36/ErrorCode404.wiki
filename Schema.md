# Users
| column_name     | data_type | details                   |
|-----------------|-----------|---------------------------|
| id              | int       | primary key, not_null     |
| email           | string    | unique, indexed, not_null |
| username        | string    | unique, indexed, not_null |
| password_digest | string    | not_null                  |
| session_token   | string    | indexed, unique, not_null |
| first_name      | string    | not_null                  |
| last_name       | string    | not_null                  |
| created_at      | datetime  | not_null                  |
| updated_at      | datetime  | not_null                  |

 * username and email are indexed, unique: true
 * first_name and last_name are required
 * session_token is indexed, unique: true
 * has many posts
 * has many comments
 * has many likes

# Question

| column_name | date_type | details               |
|-------------|-----------|-----------------------|
| id          | int       | primary_key, not_null |
| author_id   | int       | indexed, not_null     |
| title       | string    | not_null              |
| body        | string    | not_null              |
| num_likes   | int       | not_null              |
| created_at  | datetime  | not_null              |
| updated_at  | datetime  | not_null              |

 * author_id refers to the user that created the post
 * author_id is indexed
 * author_id, title, and body are required
 * belongs_to: user
 * has_many: likes
 * has_many: comments
 * has_many: answers

# Answer

| column_name | date_type | details               |
|-------------|-----------|-----------------------|
| id          | int       | primary_key, not_null |
| question_id | int       | indexed, not_null     |
| author_id   | int       | indexed, not_null     |
| title       | string    | not_null              |
| body        | string    | not_null              |
| num_likes   | int       | not_null              |
| created_at  | datetime  | not_null              |
| updated_at  | datetime  | not_null              |

 * author_id refers to the user that created the post
 * author_id is indexed
 * author_id, title, and body are required
 * belongs_to: user
 * belongs_to: question
 * has_many: likes
 * has_many: comments

# Comments
| column_name  | date_type | details               |
|--------------|-----------|-----------------------|
| id           | int       | primary_key, not_null |
| commenter_id | int       | indexed, not_null     |
| post_id      | int       | indexed, not_null     |
| body         | string    | not_null              |
| num_likes    | int       | not_null              |
| created_at   | datetime  | not_null              |
| updated_at   | datetime  | not_null              |
 * commenter_id refers to the user that created the comment
 * post_id refers to the post that the comment is under
 * commenter_id and post_id are both indexed
 * commenter_id, post_id, and body are required
 * belongs_to: post
 * belongs_to: user
 * has_many: likes


# Likes
| column_name | date_type | details                       |
|-------------|-----------|-------------------------------|
| id          | int       | primary_key, not_null         |
| liker_id    | int       | unique, indexed, not_null     |
| post_id     | string    | unique, indexed, not_null     |
| comment_id  | string    | unique, indexed, not_null     |
| created_at  | datetime  | not_null                      |
| updated_at  | datetime  | not_null                      |
 * liker_id refers to the user that liked a post or comment
 * post_id refers to the post that the like is on
 * liker_id and post_id are indexed and unique
 * belongs_to: liker
 * belongs_to: post
 * belongs_to: commenter








