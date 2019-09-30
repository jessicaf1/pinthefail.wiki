# **database schema**

## **users**

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| f_name          | string    | not null                  |
| l_name          | string    | not null                  |
| location        | string    | not null                  |
| description     | string    | not null                  |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

+ add follows and followers in model-level validation - or should this be a table itself?
+ having some trouble wrapping my head around the fact that pins can belong to many boards and also to many users, and how to account for this in the schema and in the routes


## **boards**

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| name        | string    | not null                       |
| description | string    | not null                       |
| user_id     | integer   | not null, indexed, foreign key |
| private     |  boolean  | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       | 

## **pins**

| column name | datatype | details                        |
|-------------|----------|--------------------------------|
| id          | integer  | not null, primary key          |
| name        | string   | not null                       |
| link_url    | string   | not null                       |
| user_id     | integer  | not null, indexed, foreign key |
| created_at  | datetime | not null                       |
| updated_at  | datetime | not null                       |

+ does the pin's user_id change when the pin is pinned by a user?

## **boards-pins**

| column name | data type | details |
|-------------|-----------|---------|
| board_id    | integer   |         |
| pin_id      | integer   |         |

## **follows**

| column name | data type | details  |
|-------------|-----------|----------|
| follower_id | integer   | not null |
| followee_id | integer   | not null |
| follow_type | string    | not null |