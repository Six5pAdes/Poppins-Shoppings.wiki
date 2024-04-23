# User Stories
## Users
### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the /signup page:
  * I would like to be able to enter my email, username, and preferred password on a laid-out form.
  * I would like the website to log me in upon completing the sign-up form.
    * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the /login page:
    * I would like to enter my email and password on laid-out form.
    * I would like the website to log me in upon completing the log-in form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data:
    * I would like the website to inform me of the validations I failed to pass and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User
* As an unregistered and unauthorized user, I would like an easy-to-find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the /signup or /login pages:
    * I can click on a Demo User button to log in and grant me access as a normal user.
      * So that I can test the site's features and functionality without stopping to enter credentials.

### Log Out
* As a logged-in user, I want to log out via an easy-to-find log-out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the landing page (details tbd).
      * So that I can easily log out to keep my information secure.

## 1. Products
### Create Products
* As a logged-in user, I want to be able to create a new product.
  * When I'm on the /new page:
    * I can fill out and submit a form to create a new FauxTweet.
  * When I enter invalid data:
    * I would like the website to inform me of the validations I failed to pass and repopulate the form with my valid entries.

### Viewing Products
* As a logged-in or logged-out user, I want to view all available products.
* As a logged-in or logged-out user, I want to view a specific product and its associated comments.
  * When I'm on the /products/:id page:
    * I can view its content as well as the associated comments.
      * So that I can decide whether or not I want to purchase the item.

### Updating Products
* As a logged-in user, I want to be able to edit my products by clicking an Edit button associated with the product anywhere that product appears.
  * When I'm on the /products, /products/:id, or /users/:id/products pages:
    * I can click "Edit" to make changes to the product(s) I posted.
      * So that I can fix any errors I made.

### Deleting Products
* As a logged-in user, I want to be able to delete my products by clicking a Delete button associated with the product anywhere that FauxTweet appears.
  * When I'm on the /products, /products/:id, or /users/:id/products pages:
    * I can click "Delete" to permanently delete a product I have posted.

## 2. Comments
### Create Comments
* As a logged-in user, I want to be able to post new comments.
  * When I'm on the /products/:id page:
    * I should be able to click a "create comment" button.
    * I can write and submit a new comment on a product.
      * So that I can share my comments about that product.

### Viewing Comments
* As a logged-in or logged-out user, I want to view a selection of the most recent comments on a product.
  * When I'm on the product page:
    * I can view the ten most recently posted comments.

### Updating Comments
* As a logged-in user, I want to be able to edit my comments by clicking an Edit button associated with the product.
  * When I'm on the product page:
    * I can click "Edit" to make changes to the comment(s) that I posted.
      * So that I can fix any errors I make in my comments.

### Deleting Comments
* As a logged-in user, I want to be able to delete my comments by clicking a Delete button associated with the product.
  * When I'm on the product pages:
    * I can click "Delete" to permanently delete a comment that I posted.
      * So that when I realize I shouldn't have publicly said something, I can easily remove it.