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
+ `/search`
  + `SearchBar`
+ `/search/results`
  + `SearchBar`
  + `ResultIndex`
+ `/search/artists`
  + `SearchBar`
  + `ResultIndex`
+ `/search/albums`
  + `SearchBar`
  + `ResultIndex`
+ `/search/songs`
  + `SearchBar`
  + `PlaylistItem`
+ `/browse/featured`
  + `BrowseIndex`
+ `/browse/genres`
  + `BrowseIndex`
+ `/browse/discover`
  + `BrowseIndex`
+ `/playlist/:playlistId`
  + `PlaylistItem`
+ `/artist/:artistId`
  + `AlbumsItem`
+ `/album/:albumId`
  + `PlaylistItem`
+ `/settings/:accountId`
  + `AccountItem`