## `users`
| column name  | data type      | details       |
|     :---    |     :---:      |     :---     |
| `id`           | integer        | not null, primary key, unique          |
| `email`        | string         | not null, indexed, unique      |
| `password_digest`     | string       | not null      |
| `session_token`     | string       | not null, indexed, unique      |
| `created_at`           | datetime        | not null   |
| `updated_at`           | datetime        | not null    |

## `games`
| column name  | data type      | details       |
|     :---    |     :---:      |     :---     |
| `id`           | integer        | not null, primary key, unique |
| `title`        | string         | not null      |
| `year`        | integer         | not null      |
| `description`     | text       | not null      |
| `platform`        | string         | not null      |
| `cover_img_url`     | string       | not null |


## `gameplaystatus`
| column name  | data type      | details       |
|     :---    |     :---:      |     :---     |
| `id`           | integer        | not null, primary key, unique |
| `game_id` | integer        | not null |
| `user_id`        | integer         | not null |
| `status`        | string         | not null |
| `created_at`           | datetime        | not null   |
| `updated_at`           | datetime        | not null    |

## `gameshelves`
| column name  | data type      | details       |
|     :---    |     :---:      |     :---     |
| `id`           | integer        | not null, primary key, unique |
| `user_id` | integer        | not null, foreign key |
| `title`        | string         | not null |
| `created_at`           | datetime        | not null   |
| `updated_at`           | datetime        | not null    |

## `reviews`
| column name  | data type      | details       |
|     :---    |     :---:      |     :---     |
| `id`           | integer        | not null, primary key, unique |
| `user_id` | integer        | not null, foreign key, indexed |
| `game_id`        | integer         | not null, foreign key, indexed      |
| `rating`     | integer       | not null      |
| `body`     | text       | not null |
| `created_at`           | datetime        | not null   |
| `updated_at`           | datetime        | not null    |

