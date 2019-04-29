## Frontend Routes
The components are organized as follows:
+ `Root`
  + `App`
    + `SideNavBar`
    + (main component goes here)
    + `NowPlayingBar`

The following routes, defined in `App`, will render components right of `SideNavBar` and above `NowPlayingBar`.

+ `/` (logged_out)
  + `Splash`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/browse/featured`
  + 'BrowseIndex'
+ `/playlist/:playlistId`
  + 'PlaylistIndex'
+ `/artist/:artistId`
  + 'AlbumsIndex'
+ `/album/:albumId`
  + 'PlaylistIndex'
+ `/settings/:accountId`
  + 'AccountItem'