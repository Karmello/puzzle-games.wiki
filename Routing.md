* `/` - root unavailable, always redirects to `/auth`
* `/auth` - authentication page, no matter what the initial url is, there will always be redirection to this route on the first application load to perform user authentication
* `/games/{category}` - the default route to go to after successful authentication
* `/games/sliding/boss-puzzle` - game route