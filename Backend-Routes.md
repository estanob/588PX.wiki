## HTML
* `GET/` `StaticPagesController#root`
## API Endpoints
### `users`
* `GET/api/users/:usersId` - show user information (number of posts, galleries, followers list, following list, stats)
* `POST/api/users` - sign-up page
### `session`
* `POST/api/session` - log-in user
* `DELETE/api/session` - log-out user
### `picture`
* `GET/api/pictures` - get pictures
* `GET/api/pictures/:id` - return picture
* `POST/api/pictures` - creates a picture post
* `PATCH/api/pictures/:id` - edit a picture post
* `DELETE/api/chirps/:id` - delete a picture