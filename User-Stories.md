## Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
   * When I'm on the / page:
     * I would like to be able to enter my email/username, and preferred password on a form after navigating to the sign-up link.
     * I would like the website to log me in upon successful completion of the sign-up form.
   * When I enter invalid data on the sign-up form:
     * I would like the website to inform me of the validations I failed to pass, and repopulate the form with 
     my valid entries (except my password).
     * So that I can try again without needing to refill forms I entered valid data into.

## Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the / page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form and be redirected to 
     the homepage.
    * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with 
     my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into without needing to 
    * refill forms I entered valid data into.

## Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
     * I can click on a Demo User button to log me in and allow me access as a normal user.
     * So that I can test the site's features and functionality without needing to stop and enter credentials.

## Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account.
    * So that I can easily log out to keep my information secure.

# Hosting Arenas

## Create Arenas

* As a logged in user, I want to be able to post new Arenas.
  * When I'm on the /arenas page:
    * I can create and submit a new arena.
    * So that other users can see my arenas.

## Viewing Arenas

* As a logged in or logged out user, I want to be able to view the arenas that have been posted.
  * When I'm on the /arenas page:
    * I can view arenas that have been posted.
    * So that I can read and interact with the arenas that were posted by other users.
  * As a logged out user, I want to be able to view a specific arena and its associated reviews.
    * When I'm on the /arenas/:id page:
    * I can view the content of the Arena, as well as the associated reviews and information.
    * So that I can read the Arena information and Reviews.
* As a logged in user, I want to be able to view a specific Arena and its associated Reviews and Bookings.
  * When I'm on the /arenas/:id page:
    * I can view the content of the Arena, as well as the associated Reviews and Bookings.
     *So that I can read and interact with the Arena by adding my own Review or Booking the arena I am viewing.

## Updating Arenas

* As a logged in user, I want to be able to edit my Arena by clicking an Edit button associated with the Arena anywhere that Arena appears.
  * When I'm on the /arenas, /arenas/:id, or /users/:id/arenas pages:
    * I can click "Edit" to make permanent changes to Arenas I have posted.
    * So that I can fix any errors.

## Deleting Arenas

* As a logged in user, I want to be able to delete my Arena by clicking a Delete button associated with the Arena anywhere that Arena appears.
  * When I'm on the /arenas, /arenas/:id, or /users/:id/arenas pages:
    * I can click "Delete" to permanently delete a Arena I have posted.

# Booking

## Creating a Booking
* As a logged in user, I want to be able to Book an Arena.
  * When I'm on the /arenas/:id page:
    * I can Book a Arena if it is available.

## Viewing a Booking
* As a logged out user, I want to be able to view a specific Arena and the associated Bookings.
  * When I'm on the /arenas/:id page:
    * I can view the content of the Arena, as well as the associated Bookings.
* As a logged in user, I want to be able to view a specific Arena and the associated Bookings.
  * When I'm on the /arenas/:id page:
    * I can view the content of the Arena, as well as the associated Bookings.
    * So that I can read and interact with the Reviews and Bookings posted by other Users.


## Updating a Booking
* As a logged out user, I want to be able to view a specific Arena and the associated Bookings.
  * When I'm on the /arenas/:id page:
    * I can view the content of the Arena, as well as the associated Bookings.

## Deleting a Booking
* As a logged in user, I want to be able to delete my Bookings by clicking a Delete button associated with the Bookings.
  * When I'm on the /arenas/:id or /users/:id/arenas pages
    * I can click "Delete" to permanently delete a Booking I have posted.


# Reviews

## Creating a Review
* As a logged in user, I want to be able to leave a Review on a Arena.
  * When I'm on the /arenas/:id page:
    * I can Review a Arena.
     * So that I can let other users known about my experience.

## Viewing a Review

* As a logged out user, I want to be able to view a specific Arena and the associated Reviews.
  * When I'm on the /arenas/:id page:
    * I can view the content of the Arena, as well as the associated Reviews.
* As a logged in user, I want to be able to view a specific Arena and its associated Reviews.
  * When I'm on the /arenas/:id page:
    * I can view the content of the Arena, as well as the associated Reviews.

## Updating a Review

* As a logged in user, I want to be able to edit my Reviews by clicking an Edit button associated with the Review.
  * When I'm on the /arenas/:id or /users/:id/arenas pages:
    * I can click "Edit" to make permanent changes to the Review I have posted.
    * So that I can fix any errors I make in my Reviews

## Deleting a Review

* As a logged in user, I want to be able to delete my Reviews by clicking a Delete button associated with the Review.
  * When I'm on the /arenas/:id or /users/:id/arenas pages:
    * I can click "Delete" to permanently delete a Review I have posted.