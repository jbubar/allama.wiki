# Postgres Database Schema

## `users`

| column name       | data type | details                   |
|-------------------|:---------:|---------------------------|
| `id`              |  integer  | not null, primary key     |
| `full_name`       |   string  | not null, indexed         |
| `email`           |   string  | not null, indexed, unique |
| `project_id`      |  integer  | indexed, foreign key      |
| `password_digest` |   string  | not null                  |
| `session_token`   |   string  | not null, indexed, unique |
| `created_at`      |  datetime | not null                  |
| `updated_at`      |  datetime | not null                  |

* `project_id` references `projects`
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
* index on `project_id`

## `projects`
| column name  | data type | details                        |
|--------------|:---------:|--------------------------------|
| `id`         |  integer  | not null, primary key          |
| `name`       |   text    | not null                       |
| `description`|   text    |                                |
| `due_date`   |   date    |                                |
| `owner_id`   |  integer  | not null, indexed, foreign key |
| `created_at` |  datetime | not null                       |
| `updated_at` |  datetime | not null                       |

* `owner_id` references `users`
* index on `owner_id`

## `favorites`
| column name  | data type | details                        |
|--------------|:---------:|--------------------------------|
| `id`         |  integer  | not null, primary key          |
| `user_id`    |  integer  | not null, indexed, foreign key |
| `project_id` |  integer  | not null, indexed, foreign key |
| `created_at` |  datetime | not null                       |
| `updated_at` |  datetime | not null                       |

* `user_id` references `users`
* `project_id` references `projects`
* index on `user_id`
* index on `project_id`

## `section`
| column name  | data type | details                        |
|--------------|:---------:|--------------------------------|
| `id`         |  integer  | not null, primary key          |
| `body`       |   string  | not null                       |
| `author_id`  |  integer  | not null, indexed, foreign key |
| `project_id` |  integer  | not null, indexed, foreign key |
| `created_at` |  datetime | not null                       |
| `updated at` |  datetime | not null                       |

* `author_id` references `users`
* `project_id` references `projects`
* index on `[:project_id, :user_id], unique: true`

## `tasks`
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