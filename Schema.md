# Postgres Database Schema

## `users`

| column name       | data type | details                   |
|-------------------|:---------:|---------------------------|
| `id`              |  integer  | not null, primary key     |
| `full_name`       |   string  | not null, indexed         |
| `email`           |   string  | not null, indexed, unique |
| `password_digest` |   string  | not null                  |
| `session_token`   |   string  | not null, indexed, unique |
| `created_at`      |  datetime | not null                  |
| `updated_at`      |  datetime | not null                  |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `projects`
| column name  | data type | details                        |
|--------------|:---------:|--------------------------------|
| `id`         |  integer  | not null, primary key          |
| `body`       |   text    | not null                       |
| `user_id`    |  integer  | not null, indexed, foreign key |
| `created_at` |  datetime | not null                       |
| `updated_at` |  datetime | not null                       |

* `user_id` references `users`
* index on `user_id`

## `project_users`
| column name  | data type | details                        |
|--------------|:---------:|--------------------------------|
| `id`         |  integer  | not null, primary key          |
| `body`       |   text    | not null                       |
| `user_id`    |  integer  | not null, indexed, foreign key |
| `created_at` |  datetime | not null                       |
| `updated_at` |  datetime | not null                       |

## `comments`
| column name  | data type | details                        |
|--------------|:---------:|--------------------------------|
| `id`         |  integer  | not null, primary key          |
| `body`       |   string  | not null                       |
| `author_id`  |  integer  | not null, indexed, foreign key |
| `post_id`    |  integer  | not null, indexed, foreign key |
| `created_at` |  datetime | not null                       |
| `updated at` |  datetime | not null                       |
* `author_id` references `users`
* `post_id` references `posts`
* index on `[:post_id, :user_id], unique: true`
## `connections`
| column name   | data type | details                        |
|---------------|:---------:|--------------------------------|
| `id`          |  integer  | not null, primary key          |
| `follower_id` |  integer  | not null, indexed, foreign key |
| `followed_id` |  integer  | not null, indexed, foreign key |
| `created_at`  |  datetime | not null                       |
| `updated_at`  |  datetime | not null                       |
* `follower_id` references `users`
* `followed_id` references `users`
* index on `[:follower_id, :followed_id], unique: true`