# Frontend Routes

Components are organized as follows:
* `Root`
    * `App`
        * `NavBar`
        * `Main Content`
        * `Footer`

The following routes, within `App`, will render components between `NavBar` and `Footer`.
* `/`
    * `Splash page`
* `/login`
    * `SessionForm`
* `/signup`
    * `NewUserForm`
* `/users/:userId`
    * `ProfileComponent`
    * `MyRoutesIndex`
        * `MyRoutesIndexItem`
* `/routes/create`
    * `RouteForm`
* `/routes/:routeId`
    * `RouteShow`
    * `CommentForm`
* `/routes/:routeId/edit`
    * `RouteForm`
* `/friends`
    * `FriendIndex`
        * `FriendIndexItem`