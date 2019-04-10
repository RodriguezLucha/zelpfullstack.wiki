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
  * `TopRestaurants` - Part of Splash page
* `/login` - Login for existing user
  * `Login Form`
* `/signup` - Sign up for new users
  * `Sign Up Form`
* `/search` - Search results when searching for a specific restaurant
  * `Search`
* `/restaurant/:id` - Core page containing all information for a restaurant including reviews
  * `RestaurantView`
    * `RestaurantInfo`
    * `RestaurantMap`
    * `Reviews`
* `/restaurant/:id/review` - Create or edit a review for a restaurant
