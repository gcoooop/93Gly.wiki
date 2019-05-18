# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns user information
+ `POST /api/users` - registers a user

### `session`
+ `POST /api/session` - logs in a user
+ `DELETE /api/session` - logs out a user

### `photos`
+ `GET /api/photos` - returns photos
+ `GET /api/photos/:id` - returns a photo
+ `POST /api/photos` - creates a photo
+ `EDIT /api/photos/:id/edit` - edits a photo (the actual image is not editable)
+ `DELETE /api/photos/:id` - remove a photo

### `comments`
+ `GET /api/photos/:photo_id/comments` - returns comments on a photo
+ `POST /api/photos/:photo_id/comments` - creates a comment on a photo
+ `PATCH /api/comments/:id` - edit a comment
+ `DELETE /api/comments/:id` - remove a comment

### `follows`
+ `POST /api/users/:user_id/follows` - follow a user
+ `DELETE /api/users/:user_id/follows` - unfollow a user

### `likes`
+ `POST /api/photos/:photo_id/likes` - like a photo
+ `DELETE /api/photos/:photo_id/likes` - unlike a photo
+ `POST /api/comments/:comment_id/likes` - like a comment
+ `DELETE /api/comments/:comment_id/likes` - unlike a comment