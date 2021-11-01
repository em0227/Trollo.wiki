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

- index on `email`, `unique: true`
- index on `name`
- index on `session_token`, `unique: true`

## boards
| column name | data type |             details            |
|:-----------:|:---------:|:------------------------------:|
| `id`          | integer   | not null, primary key          |
| `title`       | string      | not null          |
| `bg_color`       | string      | not null, default 'white'         |
| `author_id`  | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

- `author_id` references users
- index on `author_id` & `title`
- user can choose one of the 7 background colors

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
| column name | data type |             details            |
|:-----------:|:---------:|:------------------------------:|
|      `id `    |  integer  |      not null, primary key     |
|    `title `   |   string  |            not null            |
| `description` |    text   |                        |
|   `list_id`   |  integer  | not null, indexed, foreign key |
|  `author_id`  |  integer  | not null, indexed, foreign key |
|  `created_at` |  datetime |            not null            |
|  `updated_at `|  datetime |            not null            |

- `author_id` references users
- `list_id` reference lists
- index on `author_id` & `title` & `list_id`

## board_shares

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id    `       | integer   | not null, primary key          |
| `board_id `     | integer   | not null, foreign key |
| `co_worker_id` | integer   | not null, indexed, foreign key, unique |
| `created_at`   | datetime  | not null                       |
| `updated_at `  | datetime  | not null                       |

- `board_id` reference boards
- `co_worker_id` reference users
- index on `co_worker_id`, `unique: true`

## card_shares

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id    `       | integer   | not null, primary key          |
| `card_id `     | integer   | not null, indexed, foreign key, unique |
| `co_worker_id` | integer   | not null, indexed, foreign key |
| `created_at`   | datetime  | not null                       |
| `updated_at `  | datetime  | not null                       |

- `card_id` reference cards
- `co_worker_id` reference users
- index on `[:card_id, :co_worker_id], unique: true`
- index on `co_worker_id`, `unique: true`

## comments

| column name    | data type | details                        |
|----------------|-----------|--------------------------------|
| `id`             | integer   | not null, primary key          |
| `body`           | text      | not null, limit: 280           |
| `author_id`      | integer   | not null, indexed, foreign key |
| `parent_card_id` | integer   | indexed, foreign key           |
| `created_at`     | datetime  | not null                       |
| `updated_at`     | datetime  | not null                       |

- index on `author_id`
- index on `parent_post_id`
- `author_id` references users
- `parent_card_id` references cards


# Bonus
## notifications
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id `         | integer   | not null, primary key          |
| `content`     | text      | not null                       |
| `read`        | boolean   | not null, default false        |
| `receiver_id` | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

## tags

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| `id`          | integer   | not null, primary key     |
| `tag`         | string    | not null, indexed, unique |
| `created_at`  | datetime  | not null                  |
| `updated_at`  | datetime  | not null                  |

- index on `tag`, `unique: true`

## card_tags

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id `         | integer   | not null, primary key          |
| `card_id`     | integer   | not null, indexed, foreign key |
| `tag_id`      | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

- index on `[:card_id, :tag_id], unique: true`
- index on `tag_id`
- `tag_id` references tags
- `card_id` references cards
// As part of creating a new card or updating an old one, we'll parse through the string for any tags and create associations with them, creating new entries in tags for those that don't yet exist

## stars

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`            | integer   | not null, primary key          |
| `watcher_id`   | integer   | not null, indexed, foreign key |
| `starable_id`   | integer   | not null, indexed, foreign key |
| `starable_type` | string    | not null, indexed              |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |

- index on [:starable_type, :starable_id, :watcher_id], unique: true
- index on `watcher_id`
- `watcher_id` references users
- `starable_id` references the particular card's id or board's id
- starable_type values will be "Cards" or "Boards" // This is a polymorphic association, as both cards and boards can be starred!

