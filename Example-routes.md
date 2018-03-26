* <b>`/`</b>
  * the root is unavailable
  * always redirects to `/auth`

* <b>`/auth`</b>
  * the authentication page
  * no matter what the initial url is, there will always be redirection to this route on the first application load to perform user authentication

* <b>`/games/sliding`</b>
  * the default route to go to after successful authentication
  * the category parameter is persisted in the local storage

* <b>`/games/sliding/boss-puzzle`</b>
  * game route with no game options provided as a query string
  * for games that need options, they will be automagically retrieved from the local storage and included in a new redirection url

* <b>`/games/sliding/boss-puzzle?dimension=3&mode=NUM`</b>
  * game route with game options provided
  * query parameters validation will be performed to make sure of proper format and values