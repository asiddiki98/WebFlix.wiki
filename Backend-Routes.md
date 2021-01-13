# HTML
* `GET /` `StaticPagesController#root`
# API Endpoints
### `users`
* `POST /api/users` - sign up
### `session`
* `POST /api/session` - sign in
* `DELETE /api/session` - sign out
### `movies`
* `GET /api/movies` - movies index page
* `GET /api/movies/:movieId` - movies show page
### `genres`
* `GET /api/genres` - genres index page
* `GET /api/genres/:genreId` - filter movies by genre
### `watchlist`
* `GET /api/:userId/watchlist` - all movies in user watchlist
* `POST /api/:userId/watchlist` - add movies to user watchlist
* `DELETE /api/:userId/watchlist` - remove movies from user watchlist