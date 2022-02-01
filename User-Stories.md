## Posts
### Create
#### As a user, I can upload an image with a caption.
Acceptance Criteria:
> * Only accessible to users that are logged in.
> * Creation of post requires an image.
> * Upon successful creation, user will be redirected to the photo feed.
### Read
#### As a logged in user, I can see a list of 10+ posts on the home page.
Acceptance Criteria:
> * There should be a nav link to the home page which displays posts.
> * The list of posts should be easy to read and easy differentiate from each other.
> * Each post will display amount of likes and comments on each post.
> * When user is scrolling on the photo feed, the user will see most recent comments and amount of likes on each post.
> * When user clicks on a post, a modal will pop up showing the posts's comments and likes.
### Update
#### As an owner of a post, I should be able to edit any post that belongs to me.
Acceptance Criteria:
> * Only available to users who are logged in.
> * Only the owner of a post should be able to edit a post.
> * Only the owner should have the edit buttons displayed to them.
> * On successful post update, user should be redirected to that user's profile page.
> * Once the post's caption is edited, all users should be able to see that the caption has been edited.
### Delete
#### As an owner of a post, I should be able to delete any posts that belong to me.
Acceptance Criteria:
> * Only available to users who are logged in.
> * Only the owner of a product should be able to delete a product.
> * Only the owner should have the delete buttons displayed to them.
> * Deleting a product should redirect you to the photo feed.
## Likes
### Create
#### As a logged in user, I should be able to like posts.
Acceptance Criteria:
> * Only available to users who are logged in.
> * Users can only like posts once
### Delete
#### As a logged in user, I should be able to unlike posts.
Acceptance Criteria:
> * Only available to users who are logged in.
> * Users can only unlike posts that they have liked.
## Comments
### Create
#### As a logged in user, I should be able to leave a comment on a post.
Acceptance Criteria:
> * Only available to users who are logged in.
> * After submitting, comment should be appended to post comment list.
### Read
#### As a user, I should be able to see all comments on posts.
Acceptance Criteria:
> * Display all comments in order of date posted.
### Update
#### As a commenter on a post, I should be able to edit my comment.
Acceptance Criteria:
> * Only available to users who are logged in.
> * Only the writer of the comment should see the edit button on their comment.
> * Once a comment is edited, all users should be able to see that the comment has been edited.
### Delete
#### As a commenter on a post, I should be able to delete my comment.
Acceptance Criteria:
> * Only available to users who are logged in.
> * Only the writer of the comment should see the delete button on their comment.
## Follows/Photo Feed
### Read
#### As a user searching for a particular extension, I should be able to navigate to a page that shows extensions that may match my search terms so I don't have to remember the exact name or url of an extension.
Acceptance Criteria:
> * Using the search feature I should be able to search for users or extensions.
> * The search feature should not show false results or duplicates.
> * The search feature will be available regardless of login status.
> * The search will display only the first 20 search results.