Database Schema

# users

column name | data type | details
---|---|---
id | integer | not null, primary key
email | string | not null, indexed, unique
first_name | string | not null, indexed, unique
password_digest | string | not null
session_token | string | not null, indexed, unique
created_at | datetime | not null
updated_at | datetime | not null

- index on username, unique: true
- index on email, unique: true
- index on session_token, unique: true


# tracks

column name | data type | details
---|---|---
id | integer | not null, primary key
title | string | not null       
uploader_id | integer | not null, indexed, foreign key
created_at | datetime | not null
updated_at | datetime | not null

- uploader_id references users
- index on uploader_id


# comments

column name | data type | details
---|---|---
id | integer | not null, primary key
track_id | integer | not null, indexed, foreign key
author_id | integer | not null, indexed, foreign key
body | text | not null
created_at | datetime | not null
updated_at | datetime | not null

- track_id references tracks
- index on track_id
- author_id references users
- index on author_id


# bonus: playlists
column name | data type | details
---|---|---
id | integer | not null, primary key
title | string | not null
curator_id | integer | not null, index
created_at | datetime | not null
updated_at | datetime | not null

- curator_id references users
- index on curator_id


# bonus: likes
column name | data type | details
---|---|---
id | integer | not null, primary key
track_id | integer | not null, foreign key
user_id | integer | not null, foreign key
created_at | datetime | not null
updated_at | datetime | not null

- track_id references tracks
- index on track_id
- user_id references users
- index on user_id