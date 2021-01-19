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

# `videos`
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| `id `          | integer   | not null, primary key |
| `title`        | string    | not null              |
| `description`  | string    | not null              |
| `director` | string   | not null, unique      |
`year` | integer | not null
`duration` | integer | not null 
| `genre_id`     | integer   | not null, unique, foreign key     |
| `created_at`   | datetime  | not null              |
| `updated_at`   | datetime  | not null              |

* index on `title`
* belongs to `genre`

# `series`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `video_id`   | integer   | not null, foreign key |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

# `seasons`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `series_id`  | integer   | not null, foreign key |
| `seasons`     | integer    | not null              |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

# `genre`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `genre`       | string    | not null, unique      |
| `video_id`    | integer   | not null, unique, foreign key      |
| `description` | string    | optional              |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

* index on `genre`

# `watchlist`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `video_id`    | integer   | not null, foreign key              |
| `user_id`     | integer   | not null, foreign key              |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

* index on `user id` unique db constraint 
