# **database schema**

## **users**

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

+ add follows and followers in model-level validation - or should this be a table itself?

## **boards**

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| name        | string    | not null                       |
| user_id     | integer   | not null, indexed, foreign key |
| private     |  boolean  | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       | 

## **pins**

| column name | datatype | details                        |
|-------------|----------|--------------------------------|
| id          | integer  | not null, primary key          |
| name        | string   | not null                       |
| image_url   | string   | not null                       |
| user_id     | integer  | not null, indexed, foreign key |
| board_id    | integer  | not null, indexed, foreign key |
| created_at  | datetime | not null                       |
| updated_at  | datetime | not null                       |