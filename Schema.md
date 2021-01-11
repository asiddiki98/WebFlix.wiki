# `users`
| column name       | data type | details              | 
|-------------------|-----------|----------------------|
| `id`              | integer   | not null, primary key|
| `email`           | string    | not null, unique     |
| `username`        | string    | not null             |   
| `password_digest` | string    | not null             |
| `session_token`   | string    | not null, unique     |
| `created at`      | datetime  | not null             |
| `updated at`      | datetime  | not null             |
  
* index on `email` unique constraint 
* index on `username`
* index on `session_token` unique constraint 

# `movies`
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| `id `          | integer   | not null, primary key |
| `title`        | string    | not null              |
| `description`  | string    | not null              |
| `watchlist_id` | integer   | not null, unique      |
| `genre_id`     | integer   | not null, unique      |
| `created_at`   | datetime  | not null              |
| `updated_at`   | datetime  | not null              |

* index on `title`
* belongs to `watchlist`
* belongs to `genre`

# `genre`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `genre`       | string    | not null, unique      |
| `movie_id`    | integer   | not null, unique      |
| `description` | string    | optional              |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

* index on `genre`

# `watchlist`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `movie_id`    | integer   | not null              |
| `user_id`     | integer   | not null              |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

* index on `user id` unique db constraint 
