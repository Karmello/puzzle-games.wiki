<pre><b>/</b></pre>
  * the root is unavailable
  * always redirects to `/auth`

<pre><b>/auth</b></pre>
  * the authentication page
  * no matter what the initial url is, there will always be redirection to this route on the first application load to perform user authentication

<pre><b>/games/sliding</b></pre>
  * the default route to go to after successful authentication
  * the category parameter is persisted in the local storage

<pre><b>/games/sliding/boss-puzzle</b></pre>
  * game route with no game options provided as a query string
  * for games that need options, they will be automagically retrieved from the local storage and included in a new redirection url

<pre><b>/games/sliding/boss-puzzle?dimension=3&mode=NUM</b></pre>
  * game route with game options provided
  * query parameters validation will be performed to make sure of proper format and values