## Front End Routes
* ```/```
  * ```Homepage Component```
* ```/login```
  * ```New Session Form``` when logged out
  * redirects to ```Homepage``` when logged in
* ```/signup```
  * ``` New User Form``` when logged out
  * redirects to ```Homepage``` when logged in
* ```/user/:id```
  * ```User's Homepage``` when logged in
  * redirects to ```Login``` when logged out 
* ```/questions```
  * ```Component to display all questions```
* ```/questions/:id```
  * ```Component to display a specific question```
    * ```Component for relevant answers and comments to the question```
    * ```AnswerForm```
    * ```Like Components for both Answer and Questions```
* ```questions/:id/comment```
  * ```CommentForm for Question```
  * when submitting, will redirect to ```Login``` if the user is logged out, otherwise will make a post request
* ```answers/:id/comment```
  * ```CommentForm for Answer```
  * when submitting, will redirect to ```Login``` if the user is logged out, otherwise will make a post request

