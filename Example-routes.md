### <pre>/</pre>
  * the root is unavailable
  * always redirects to `/auth`

### <pre>/auth</pre>
  * the authentication page
  * no matter what the initial url is, there will always be redirection to this route on the first application load to perform user authentication

### <pre>/games/sliding</pre>
  * the default route to go to after successful authentication
  * the category parameter is persisted in the local storage

### <pre>/games/sliding/boss-puzzle</pre>
  * game route with no game options provided as a query string
  * for games that need options, they will be automagically retrieved from the local storage and included in a new redirection url

### <pre>/games/sliding/boss-puzzle?dimension=3&mode=NUM</pre>
  * game route with game options provided
  * query parameters validation will be performed to make sure of proper format and values