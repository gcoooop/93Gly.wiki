## Frontend Routes
The components are organized as follows:
+ `Root`
  + `App`
    + `NavBar`
    + (main component)
    + `Footer`

The following routes will take the place of the "main component".

+ `/`
  + `Splash`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/users`
  + `UsersIndex`
    + `UsersIndexItem`
      + `UsersFollow`
+ `/users/:id`
  + `UsersShow`
    + `UsersFollow`
    + `FollowersIndex` (modal)
    + `FollowingIndex` (modal)
  + `PostIndex`
      + `PostIndexItem`
      + `PostLike`
+ `/manage`
  + `PostIndex`
    + `PostIndexItem`
  + `EditPostForm`
  + `CreatePostForm` (modal)
+ `/posts`
  + `PostIndex`
    + `PostIndexItem`
      + `PostLike`
+ `/posts/:id`
  + `PostShow`
    + `LikersIndex` (modal)
    + `PostLike`
    + `CreateCommentForm`
    + `CommentsIndex`
      + `CommentsIndexItem`