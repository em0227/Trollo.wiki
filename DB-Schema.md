# Postgres Database Schema
## users

|   column name   | data type |          details          |
|:---------------:|:---------:|:-------------------------:|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `name`            | string    | not null, indexed         |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

-index on `email`, unique: true
-index on `name`
-index on `session_token`, unique: true

## boards
| column name | data type |             details            |
|:-----------:|:---------:|:------------------------------:|
| `id`          | integer   | not null, primary key          |
| `title`       | text      | not null, limit: 280           |
| `author_id`  | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

- `author_id` references users
- index on `author_id` & `title`

## lists

| column name | data type |             details            |
|:-----------:|:---------:|:------------------------------:|
| `id`          | integer   | not null, primary key          |
| `title`       | string    | not null                       |
| `board_id`    | integer   | not null                       |
| `author_id`   | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

- `author_id` references users
- `board_id` references boards
- index on `author_id` & `title`

## cards



## tags

## stars

## comments