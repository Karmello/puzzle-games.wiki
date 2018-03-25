* `/` - root unavailable, always redirects to `/auth`
* `/auth` - authentication page, no matter what the initial url is, there will always be redirection to this route on the first application load to perform user authentication
* `/games/{category}` - the default route to go to after successful authentication, the `category` parameter is persisted in local storage
* `/games/sliding/boss-puzzle` - game route with no options provided as a query string, for games that need options, they will be automagically retrieved from local storage and included in a new redirection url