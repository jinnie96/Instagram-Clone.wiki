# API-Routes
This web app uses the following API routes to both dynamically update and redirect the page to create a single-page-app-like feel for the user for specific features.

## Session
* A user can sign up, log in, and log out.
  * `GET /signup`
  * `POST /signup`
  * `GET /login`
  * `POST /login`
  * `POST /logout`

## Users
* A logged in user can view their profile page, which displays their user bio and all of the user's posts. The user bio displays username, name, bio, total post count, follower count, and following count without causing a refresh/redirect.
  * `GET /:username` (profile)
  * `GET /:username/followers` (user followers)
  * `DELETE /:username/followers`
  * `GET /:username/following` (user following)
  * `DELETE /:username/following`
  * `GET /posts/:postId` (post modal)
  * `PUT /posts/:postId`
  * `DELETE /posts/:postId`

## Posts
* A logged in user can view, add, edit, and delete a post that belongs to or were created by them.
  * `GET /posts`
  * `POST /posts`
  * `PUT /posts/:postId`
  * `DELETE /posts/:postId`

## Comments
* A logged in user may view, add, edit, and delete a comment without causing a refresh/redirect.
  * `GET /posts/:postId/comments`
  * `POST /posts/:postId/comments`
  * `PUT /posts/:postId/comments/:commentId`
  * `DELETE /posts/:postId/comments/:commentId`

## Likes
* A logged in user may view and delete a like on posts that belong to them or were created by them without causing a refresh/redirect.
  * `GET /posts/:postId`
  * `POST /posts/:postId`
  * `PUT /posts/:postId/likes/:likeId`
  * `DELETE /posts/:postId/likes/:likeId`

## Follows
* A logged in user may view, add, and delete user following without causing a refresh/redirect.
  * `GET /following`
  * `POST /following`
  * `DELETE /following/:id`