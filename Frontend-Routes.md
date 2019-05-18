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
  + `PhotosIndex`
      + `PhotosIndexItem`
      + `PhotosLike`
      
+ `/users/manage`
    + `PhotosIndex`
        + `PhotosIndexItem`
    + `EditPhotoForm`
    + `CreatePhotoForm`
  
+ `/photos`
  + `PhotosIndex`
      + `PhotosIndexItem`
        + `PhotosLike`
      
+ `/photos/:id`
  + `PhotosShow`
    + `PhotosLike`
  + `CommentsIndex`
    + `CommentsIndexItem`
