## Frontend Routes
The components are organized as follows:
+ `Root`
  + `App`
    + `SideNavBar`
    + (main component goes here)
    + `NowPlayingBar`

The following routes, defined in `App`, will render components right of `SideNavBar` and above `NowPlayingBar`.

+ `/`
  + `Splash`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
### Search
+ `/search`
  + `SearchBar`
+ `/search/results/:searchText`
  + `SearchBar`
  + `ResultIndex`
+ `/search/artists/:searchText`
  + `SearchBar`
  + `ResultIndex`
+ `/search/albums/:searchText`
  + `SearchBar`
  + `ResultIndex`
+ `/search/songs/:searchText`
  + `SearchBar`
  + `PlaylistItem`
### Browse
+ `/browse/featured`
  + `BrowseIndex`
+ `/browse/genres`
  + `BrowseIndex`
+ `/browse/discover`
  + `BrowseIndex`
### Playlist, Album, Artist
+ `/playlist/:playlistId`
  + `PlaylistItem`
+ `/album/:albumId`
  + `PlaylistItem`
+ `/artist/:artistId`
  + `ArtistItem`
### User
+ `/settings/:accountId`
  + `AccountItem`