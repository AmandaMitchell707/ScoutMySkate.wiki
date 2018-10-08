# `Database Schema`

## `users`
**column name**      | **data type** | **details**
---------------------|---------------|-----------------------
`id`                 | integer       | not null, primary key
`username`           | string        | not null, indexed, unique
`email`              | string        | not null, indexed, unique
`password_digest`    | string        | not null
`session_token`      | string        | not null, indexed, unique
`created_at`         | datetime      | not null
`updated_at`         | datetime      | not null

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true


## `routes`
**column name**      | **data type** | **details**
---------------------|---------------|-----------------------
`id`                 | integer       | not null, primary key
`map_center`         | array         | not null
`zoom`               | integer       | not null
`description`        | text          | optional
`author_id`          | integer       | not null, foreign key
`created_at`         | datetime      | not null
`updated_at`         | datetime      | not null

* index on author_id


## `comments`
**column name**      | **data type** | **details**
---------------------|---------------|-----------------------
`id`                 | integer       | not null, primary key
`body`               | text          | not null
`route_id`           | integer       | not null, foreign key
`author_id`          | integer       | not null, foreign key
`created_at`         | datetime      | not null
`updated_at`         | datetime      | not null

* index on route_id
* index on author_id


## `friends`
**column name**      | **data type** | **details**
---------------------|---------------|-----------------------
`id`                 | integer       | not null, primary key
`user_id1`           | integer       | not null, foreign key
`user_id2`           | integer       | not null, foreign key
`created_at`         | datetime      | not null
`updated_at`         | datetime      | not null

* joins table for many to many relationship between users
* index on user_id1
* index on user_id2
