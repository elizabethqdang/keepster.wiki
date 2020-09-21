Database Schema

# users

column name | data type | details
---|---|---
id | integer | not null, primary key
email | string | not null, indexed, unique
first_name | string | not null, indexed, unique
last_name | string | not null, indexed, unique
password_digest | string | not null
session_token | string | not null, indexed, unique
created_at | datetime | not null
updated_at | datetime | not null

- index on email, unique: true
- index on session_token, unique: true


# notes

column name | data type | details
---|---|---
id | integer | not null, primary key
title | string | not null  
note | string | not null    
user_id | integer | not null, indexed, foreign key
created_at | datetime | not null
updated_at | datetime | not null

- user_id references users
- index on user


# lists

column name | data type | details
---|---|---
id | integer | not null, primary key
user_id | integer | not null, indexed, foreign key
title | string
list_items | text
completed_items | text 
created_at | datetime | not null
updated_at | datetime | not null
