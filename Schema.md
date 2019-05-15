# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `:username, :email, unique: true`
+ index on `:session_token, unique: true`
  
## `photos`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `photo_url`          | string    | not null                       |
| `photographer_id`    | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `:photographer_id` references `users`
+ index on `:photographer_id`
  
## `follows`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `followee_id`     | integer   | not null, indexed, foreign key |
| `follower_id`     | integer   | not null, indexed, foreign key |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `:followee_id`, `:follower_id` references `users`  
+ index on `[:followee_id, :follower_id], unique: true`
+ index on `:followee_id, :follower_id`
