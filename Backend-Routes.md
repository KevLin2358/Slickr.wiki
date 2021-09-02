### HTML
* `GET / StaticPagesController#root`

### API Endpoints

### users
* `GET/api/users` - users home page with albums and uploaded images
* `POST/api/users` - sign up

### session
* `POST/api/session` - log in
* `DELETE/api/session` - log out

### photos
* `GET/api/photos` - returns all photos
* `GET/api/photos/:id` - returns a photo
* `POST/api/photos` - add a photo
* `PATCH/api/photos/:id` - edit a photos description
* `DELETE/api/photos/:id` - delete a photo

### albums
* `GET/api/albums` - return all albums
* `GET/api/albums/:id` - returns an albums
* `POST/api/albums` - add album
* `PATCH/api/albums/:id` - edit album
* `DELETE/api/albums/:id` - delete album

### comments
* `POST/api/photos/:id/comments` - make a comment on photo
* `DELETE/api/photos/:id/comments/:id` - delete a comment on a photo

### tags
* `POST/api/photos/:id/tags` - add a tag
* `DELETE/api/photos/:id/tags/:id` - delete a tag

### followers
* `POST/api/users/:id/followers/:id` - follow a person
* `DELETE/api/users/:id/followers/:id` - unfollow a person