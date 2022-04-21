# Backend Routes
## HTML
* ```GET/``` - ``` StaticsPageController#root ```
## API Endpoints
### ```Users```
* ```GET/api/users``` - Returns all users of the site. Can be filtered using search function
* ```GET/api/users/:id``` - Shows the information of the specific user that matches the id 
* ```POST/api/users``` - User Sign Up Page
### ```Questions```
* ```GET/api/questions``` - returns all questions
* ```GET/api/questions/:id``` - returns the specific question with that id
* ```POST/api/questions``` - create a new question
* ```PATCH/api/questions/:id``` - edit a question
* ```DELETE/api/questions/:id``` - delete a question
### ```Answers```
* ```GET/api/answers``` - returns all answers
* ```GET/api/answers/:id``` - returns the specific answer with that id
* ```POST/api/answers``` - create a new answer
* ```PATCH/api/answers/:id``` - edit an answer
* ```DELETE/api/answers/:id``` - delete an answer
### ```Comments```
* ```GET/api/comments``` - returns all comments to a specific post
* ```GET/api/comments/:id``` - returns a specific comments under a specified post
* ```POST/api/comments``` - create a new comment to a specific post
* ```PATCH/api/comments/:id``` - edit a specified comment under a specific post
* ```DELETE/api/comments/:id``` - delete a specified comment under a specific post
### ```Likes```
* ```POST/api/likes/``` - upvote or downvote a post or comment
* ```DELETE/api/likes/``` - remove the upvote or downvote to a post or comment


