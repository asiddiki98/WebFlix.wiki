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
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/browse`
  + `MovieIndex`
    + `MovieIndexItem`
+ `/genre`
  + `GenreIndex`
    + `GenreIndexItem`
+ `/genre/:genreId`
  + `GenreIdIndex`
    + `GenreIdIndexItem`
+ `/watchlist`
  + `WatchlistIndex`
    + `WatchlistIndexItem`
