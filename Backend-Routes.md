# Backend Routes
## HTML
* ```GET/``` - ``` StaticsPageController ```
## API Endpoints
### ```Users```
* ```GET/api/users``` - Returns all users of the site. Can be filtered using search function
* ```GET/api/users/:id``` - Shows the information of the specific user that matches the id 
* ```POST/api/users``` - User Sign Up Page
### ```Posts```
* ```GET/api/posts``` - returns all posts (subject to change)
* ```GET/api/posts/:id``` - returns the specific post with that id
* ```POST/api/posts``` - create a new post
* ```PATCH/api/posts/:id``` - edit a post
* ```DELETE/api/posts/:id``` - delete a post
### ```Comments```
* ```GET/api/post/:id/comments``` - returns all comments to a specific post
* ```GET/api/posts/:id/comments/:id``` - returns a specific comments under a specified post
* ```POST/api/posts/:id/comments``` - create a new comment to a specific post
* ```PATCH/api/posts/:id/comments/:id``` - edit a specified comment under a specific post
* ```DELETE/api/posts/:id/comments/:id``` - delete a specified comment under a specific post
### ```Likes```
* ```POST/api/likes/``` - upvote or downvote a post or comment
* ```DELETE/api/likes/``` - remove the upvote or downvote to a post or comment


