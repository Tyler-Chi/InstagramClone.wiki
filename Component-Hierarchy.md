

* Root
  * App
      * NavBar
      * Mainpage
      * Footer

# NavBar

* NavBar
  * Components:
     * `SessionButtonsContainer + SessionButtons` (these are signin/signout)

# Posts

* PostIndexContainer + PostIndex
   * Route: /#/dashboard
   * State: posts,users
   * Components:
      * PostIndexItem
         * State: posts[:id] , users[:id] , ui

* Profile Index Container + Post Index
   * Route: /#/users/:userId
   * State : posts, users
   * Components:
      * PostIndexItem
          * State: posts[:id], users[:id], ui
* PostShowContainer + PostShow
  * Route: /#/posts/:postId
  * State: posts[:id] , users[:id], ui

* PostFormContainer + PostForm
   * Route: /#/posts/new
   * State: errors.postForm

# Session
      
* SessionformContainer + SessionForm
  * Route: /#/login and /#/signup
  * State: errors.login

# UsersSearch

* UserSearchIndexcontainer + UserSearchIndex
  * Route: /#/
  * State: ui
  * Components:
     * UserSearchIndexItem
     * State: none 

ask if comments should be nested under photo index/photo show, because each of the photos have comments. 