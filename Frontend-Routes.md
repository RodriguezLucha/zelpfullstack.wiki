# Component Organization

* Root
  * App
    * NavBar with Search
    * (main component goes here)
    * Footer

# Routes
The following routes, defined in App, will render components between NavBar and Footer.

* `/`
  * `Home` - Splash page
* `/login` - Login for existing user
  * `Login Form`
* `/signup` - Sign up for new users
  * `Sign Up Form`
* `/restaurant/:name` - Core page containing all information for a restaurant including reviews
  * `RestaurantView`
    * `RestaurantInfo`
    * `RestaurantMap`
    * `Reviews`
      * `ReviewView`
