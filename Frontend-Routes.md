The basic component structure is as follows:

* Root
  * Provider
    * App
      * BrowserRouter
        * Pages
          * Navbar
          * Switch
            * Routes
              * SplashPage
              * Login
              * Signup
              * UserHome
              * Board

The following routes will render depending on the current url path:

* /
  * If a valid current user, redirect to /users/:id/boards
  * If no current user, show splash page
* /login
  * A login page, with Demo User option, as well as a Sign Up button
* /signup
  * A multi-step form allowing a user to signup for an account
* /users/:userid/boards
  * a home page listing all of a user's boards
* /boards/:boardid
  * a page displaying a board and all of its associated lists