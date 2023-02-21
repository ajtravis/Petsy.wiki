# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form modal.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, name, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form and close the modal upon submit.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the modal with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in modal.
  * When I'm on the `/login` modal:
    * I would like to be able to enter my email and password on a clearly laid out modal.
    * I would like the website to log me in upon successful completion of the log-in form, and close the modal after.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up modal:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the modal with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.

## Product Listings

### Create A Product

* As a logged in user, I want to be able to post products for sale.
  * When I'm on the `/new-product` page:
    * A modal will open for me to input information about the product that I wish to list.
    * I can create a new product listing that other users can see and add to their carts.
      

### Viewing Products

* As a logged in _or_ logged out user, I want to be able to view a selection of products.
  * When I'm on the `/products` page:
    * I can view a selection of products and click on individual products to view their details.
     

### Updating Products

* As a logged in user, I want to be able to edit my product listings by clicking an Edit button associated with the product.
  * Clicking the edit button will open up a modal containing pre-populated information about my product that I can change and submit.

### Deleting Products

* As a logged in user, I want to be able to delete my Products by clicking a Delete button associated with the product on my listings page.

## Shopping Cart

### Add to cart

* As a logged in user, I want to be able to add a product (or products) to my cart.
  * When I'm on the product page:
    * I can click an add to cart button to add this product to my shopping cart.
      

### Viewing My Cart

* As a logged in user, I want to be able to view the products in my cart.
`*When clicking on the my-cart icon, I will be redirected to the '/my-cart' page (not modal).
  * When I'm on the `/my-cart` page:
    * I can view the products that I have added to my cart.
     

### Updating Cart

* As a logged in user, I want to be able to change the quantity of items that are in my cart.
  * I can click on arrow buttons next to the product name or manually type in a number to change the quantity.
 
### Deleting Products

* As a logged in user, I want to be able to delete an item from my cart.
  *I can click a delete button next to the product in my cart in order to remove it from my shopping cart.
    