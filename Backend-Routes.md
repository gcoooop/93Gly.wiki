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

### `posts`
+ `GET /api/posts` - returns posts
+ `GET /api/posts/:id` - returns a posts
+ `POST /api/posts` - creates a posts
+ `PATCH /api/posts/:id` - edits a posts (the actual image should not be editable)
+ `DELETE /api/posts/:id` - remove a posts

### `comments`
+ `GET /api/posts/:post_id/comments` - returns comments on a post
+ `POST /api/posts/:post_id/comments` - creates a comment on a post
+ `PATCH /api/comments/:id` - edit a comment
+ `DELETE /api/comments/:id` - remove a comment

### `follows`
+ `POST /api/users/:user_id/follows` - follow a user
+ `DELETE /api/users/:user_id/follows` - unfollow a user

### `likes`
+ `POST /api/posts/:post_id/likes` - like a post
+ `DELETE /api/posts/:post_id/likes` - unlike a post