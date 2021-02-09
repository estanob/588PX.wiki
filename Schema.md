## `users`
|  column name | data type | details |
|---|---|---|
| `id` | integer  | not null, primary key  |
| `username` | string | not null, indexed, unique |
| `password_digest`  | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at`  | datetime | not null |
* index on `email, session_token, unique: true`

## `pictures`
|  column name | data type | details |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `location` | string | not null |
| `caption` | string | |
| `uploader_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `uploader_id` references `users`
* index on `uploader_id`
* `caption` is not required for all pictures

## `galleries`
| column name | data type | details |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `title` | string | not null |
| `creator_id` | integer| not null, indexed, foreign_key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `creator_id` references `users`

## `pictures_to_galleries`
| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key |
| `picture_id` | integer | not null, indexed, foreign_key |
| `gallery_id` | integer | not null, indexed, foreign_key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `picture_id` references `pictures`
* `gallery_id` references `galleries`

## `likes`
|  column name | data type | details |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `liker_id` | integer | not null, indexed, foreign_key |
| `picture_id` | integer | not null, indexed, foreign_key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `liker_id` references `users`
* `picture_id` references `pictures`

## `follows`
| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key |
| `follower_id` | integer | not null, indexed, foreign key |
| `followee_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `follower_id` and `followee_id` refer to `users`
* index on `follower_id` and `followee_id`