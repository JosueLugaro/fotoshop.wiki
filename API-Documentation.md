# API documentation 

## Photos
Can read, add, and delete photos
* `GET /photos` Get all photos
* `GET /photos/:photoId` Get a specific photo
* `POST /photos` Post a photo
* `DELETE /photos/:photoId` Delete a photo

## Albums
Can read, add, edit, and delete albums
* `GET /albums` Get all albums
* `GET /albums/:albumId` Get a specific album
* `POST /albums` Post a new album
* `POST /albums/:albumId` Add a photo to an album
* `DELETE /albums/:albumId` Delete an album
* `DELETE /albums/:albumId/:photoId` Delete a specific photo from an album

## Comments 
Can read, add, edit, and delete comments on photos
* `GET /photos/:photoId/comments` Get all the comments on a specific photo
* `POST /photos/:photoId/comments` Post a comment on a specific photo
* `PATCH /photos/:photoId/comments/:commentId` Edit/Update a comment
* `DELETE /photos/:photoId/comments/:commentId` Delete a comment