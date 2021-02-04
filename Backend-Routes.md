## HTML
* `GET/` `StaticPagesController#root`
## API Endpoints
### `users`
* `GET/api/users/:usersId` - show user information (number of posts, galleries, followers list, following list, stats)
* `POST/api/users` - sign-up page
### `session`
* `POST/api/session` - log-in user
* `DELETE/api/session` - log-out user
### `pictures`
* `GET/api/pictures` - return relevant pictures (filtered by `data`/`params`)
* `GET/api/pictures/:id` - return picture
* `POST/api/pictures` - creates a picture post
* `PATCH/api/pictures/:id` - edit a picture post
* `DELETE/api/chirps/:id` - delete a picture
### `galleries`
* `GET/api/galleries` - get galleries
* `GET/api/galleries/:id` - return gallery
* `POST/api/galleries` - creates a gallery
* `PATCH/api/galleries/:id` - edit gallery
* `DELETE/api/galleries/:id` - delete a gallery
### `likes`
* `POST/api/likes` - like a picture
* `DELETE/api/likes/:id` - unlike a picture