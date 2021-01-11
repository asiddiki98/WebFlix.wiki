# `*users*`
| column name     | data type | details          | 
|-----------------|-----------|------------------|
| id              | integer   | not null         |
| email           | string    | not null, unique |
| password_digest | string    | not null         |
| session_token   | string    | not null, unique |
| created at      | datetime  | not null         |
| updated at      | datetime  | not null         |