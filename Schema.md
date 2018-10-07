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
**column name**   | **data type** | **details**
------------------|---------------|-----------------------
`id`              | integer       | not null, primary key
`map_center`      | array         | not null
`zoom`            | integer       | not null
`author_id`       | integer       | not null, indexed
`created_at`      | datetime      | not null
`updated_at`      | datetime      | not null

* author_id references users table
* index on author_id
* map_center will be a 2 item array with a latitude and longitude value


## `comments`
**column name**      | **data type** | **details**
---------------------|---------------|-----------------------
`id`                 | integer       | not null, primary key
`body`               | text          | not null
`route_id`           | integer       | not null, indexed
`author_id`          | integer       | not null, indexed
`created_at`         | datetime      | not null
`updated_at`         | datetime      | not null

* author_id references users table
* route_id references routes table
* index on route_id
* index on author_id


## `friends`
**column name**      | **data type** | **details**
---------------------|---------------|-----------------------
`id`                 | integer       | not null, primary key
`user_id1`           | integer       | not null, indexed
`user_id2`           | integer       | not null, indexed
`created_at`         | datetime      | not null
`updated_at`         | datetime      | not null

* joins table for many to many relationship between users
* user_id1 and user_id2 both reference users table
* index on user_id1
* index on user_id2
