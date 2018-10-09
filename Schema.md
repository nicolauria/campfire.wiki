## `users`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`username  `      | string    | not null, indexed, unique
`email`   	  | string    | not null, unique
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique

`has_many` messages, conversations, received_conversations

## `channels`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`name  `      	  | string    | not null, indexed, unique
`private` 	  | boolean   | not null
`description`     | string    | not null

`has_many` messages

## `messages`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`body  `      	  | text      | not null
`user_id` 	  | integer   | not null
`channel_id` 	  | integer   | not null

`belongs_to` user, channel

## `conversation (direct message)`
column name     | data type | details
----------------|-----------|-----------------------
`id `              | integer   | not null, primary key
`body  `      	   | text      | not null
`user_id` 	   | integer   | not null
`receiving_user_id`| integer   | not null

`belongs_to` user, receiving_user

## `permissions` (joins table)
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`user_id  `       | integer   | not null, indexed
`channel_id`      | integer   | not null, indexed

## `subscriptions` (joins table)
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`user_id  `       | integer   | not null, indexed
`channel_id` 	  | integer   | not null, indexed