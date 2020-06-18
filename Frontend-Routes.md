# **Frontend Routes**

Components are organized as follows:

* `Root`
  * `App`
    * `NavBar`
      * Home
      * TV Shows
      * Movies
      * My List
      * Search
    *  main component
    * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

* `/`
  * `VideoIndex`
     * `VideoIndexItem`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/users/:userId/`
  * `ProfileComponent` (**BONUS** - if time allows)
* `/users/:userId/my-list`
  * `VideoIndex`
    * `VideoIndexItem`