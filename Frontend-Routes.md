# **Frontend Routes**

Components are organized as follows:

* `Root`
  * `App`
    * `NavBar`
      * Home
      * My List
      * Search (Input text)
    *  main component
    * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

* `/browse`
  * `VideoIndex`
     * `VideoIndexItem`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/favorites`
  * `VideoIndex`
    * `VideoIndexItem`
* `/users/:userId/`
  * `ProfileComponent` (**BONUS** - if time allows)