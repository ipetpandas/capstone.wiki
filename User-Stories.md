# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the home page.
      * So that I can easily log out to keep my information secure.


---------------------

## Cart

### View Cart
* As a logged in user, I want to be able to view current games added to the cart.
  * When I'm on the `/cart` page:
    * I can view all my cart games that I've added.

### Add games to Cart
* As a logged in user, I want to be able to add games to my cart.
  * I would like to be able to add games from the individual game page (`/games/:id`) that will then direct me to the `/cart` page.

### Delete games from Cart
* As a logged in user, I want to be able to remove games from my cart.
  * When I'm on the `/cart` page:
    * I can freely remove games that I've added to my cart by clicking the remove button.

---------------------

## Library

### View games in library
* As a logged in user, I want to be able to view games that I've purchased in my library.
  * When I'm on the `/library` page:
    * I can view all games that I've purchased.

---------------------

## Reviews

### View Reviews
* I want to be able to view all the current reviews for a game.
  * When I'm on the `/games/:id` page:
    * I can see all the reviews left for that particular game.
* As a logged in user, I want to be able to view all the reviews I've created for each game.

### Create a Review
* As a logged in user, I want to be able to create a review on a game I've purchased.
  * I would like to be able to enter review details on a clearly laid out form.

### Edit and Delete Review
* As a logged in user, I want to be able to edit or delete a review I've made on a game I've purchased.
  * I would like to be able to edit review details on a clearly laid out form:
    * I would like the website to render the review with updated info on completion of the form.

---------------------

## Wishlist

### View Wishlist
* As a logged in user, I want to be able to view all games I have added to my wishlist.

### Add to Wishlist
* As a logged in user, I want to be able to add games I do not own to my wishlist.

### Delete game from Wishlist
* As a logged in user, I want to be able to remove a game from my wishlist.

---------------------

## Games

### View Games
* I want to be able to view all games available.
  * When I'm on the `/` page:
    * I can view all games.