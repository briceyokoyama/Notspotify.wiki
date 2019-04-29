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
+ `/browse/featured`
  + `BrowseIndex`
+ `/browse/genres`
  + `BrowseIndex`
+ `/browse/discover`
  + `BrowseIndex`
+ `/playlist/:playlistId`
  + `PlaylistIndex`
+ `/artist/:artistId`
  + `AlbumsIndex`
+ `/album/:albumId`
  + `PlaylistIndex`
+ `/settings/:accountId`
  + `AccountItem`