# Component Structure 
+ `Root`
  + `App`
    + `NavBar`
    + `Main Component`
    + `Footer`

# Main Component Routes and Sub-Components
+ `/`
  + `splash`
+ `/login`
  + `LoginForm`
+ `/signup`
  + `SignupForm`
+ `/browse`
  + `VideoIndex`
    + `VideoIndexRow`
      + `VideoIndexItem`
+ `/video/:videoId`
  + `VideoShow`
+ `/genre`
  + `GenreIndex`
    + `GenreIndexRow`
      + `GenreIndexItem`
+ `/genre/:genreId`
  + `GenreIdIndex`
    + `GenreIdIndexRow`
      + `GenreIdIndexItem`
+ `/watchlist`
  + `WatchlistIndex`
    + `WatchlistIndexItem`
