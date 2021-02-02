# users
|  column name | data type | details |
|---|---|---|
| id  | integer  | not null, primary key  |
| username | string | not null, indexed, unique |
| password_digest  | string | not null |
| session_token | string | not null, indexed, unique |
| updated_at  | datetime | not null |
| gallery_id | integer | not null |
* index on `email, session_token, unique: true`

# pictures
|  column name | data type | details |
|---|---|---|
| id  | integer  | not null, primary key  |
| uploader_id | integer | not null, indexed |
| location | string | not null |
| created_at | datetime | not null |
| updated_at  | datetime | not null |
| gallery_id | integer | not null |
* `uploader_id` references `users`
* `gallery_id` references `galleries`
* index on `uploader_id`

# galleries
| column name | data type | details |
|---|---|---|
| id  | integer  | not null, primary key  |
| title | string | not null |
| uploader_id | integer| not null, indexed |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* `uploader_id` references `users`


# likes
|  column name | data type | details |
|---|---|---|
| id  | integer  | not null, primary key  |
| liker_id | integer | not null, indexed |
| picture_id | integer | not null, indexed |
* `liker_id` references `users`
* `picture_id` references `pictures`