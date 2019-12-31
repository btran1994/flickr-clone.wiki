**Database Schema**
------
### `users`
**Column Name** | **Data Type** | **Details**
--- | --- | ---
`id` | integer | not null, primary key
`username` | string | not null, unique
`email` | string | not null, unique
`password_digest` | string | not null
`session_token` | string | not null, unique
`created_at` | datetime | not null
`updated_at` | datetime | not null

* index on `username`, unique: true
* index on `email`, unique: true
* index on `session_token`, unique: true

------
### `photos`
**Column Name** | **Data Type** | **Details**
--- | --- | ---
`id` | integer | not null, primary key
`user_id` | index| not null, unique, foreign key
`group_id` | index| not null, unique, foreign key
`created_at` | datetime | not null
`updated_at` | datetime | not null