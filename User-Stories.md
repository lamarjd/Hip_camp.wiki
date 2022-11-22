# User Stories

## Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

## Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

## Demo User

* As an unregistered and unauthorized user, I would like a button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

## Log Out

* As a logged in user, I want to log out with a log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a splash page.
      * So that I can easily log out to keep my information secure.


## Spots
     
* As an authorized OR unauthorized user, at `/spots`,  I can browse the website for all spots that exist, regardless of availability. I can browse all locations and see the reviews for each spot, view pictures.
  * Only a logged in user is able to book a spot.
* As a logged in user, I can input the dates I'd like to stay at the location of choice. If the location isn't already booked, I can book it and lock in that spot with my details.
* As a logged in user, I can host a location that I own to the website by adding pictures, description, location, and allow other users to book it.    

## Reviews

* As an authorized OR unauthorized user, I can see the reviews associated with each spot. 
* As a logged in user, I can leave a review for places that I have visited. I can give it a simple rating and leave a comment on each review.
 * I can edit or delete my review as needed.

## Search

* As an authorized OR unauthorized user, I can search all locations using certain letters, words, or combination of words, letters, or any character. The search bar will be at the top of the page in the navigation bar. The grouping of spots will change based on the search results.  The search arguments, in the search bar, will persist after the search is made, and I can update the character input as needed to modify, or fine tune the search.

## WishList

* As an authorized user, there will be times I'm looking for specific spots in a location, but I may find a different spot that looks like I would like to visit in the future. I will be able to save the spot for booking later via an "Add to WishList" button that is displayed on each item.
  * I can then click on the "Wishlist" in the navigation bar to view all spots I've added to my wishlist. Within my wishlist, I can select and add any item to my booking, update the list, or delete any spot from my wishlist.
  * The Wishlist feature will only be activated for signed in users/member. If I try to click on the "Wishlist" button in the navigation bar, I will receive a prompt saying that I must be a logged in user to user to take advantage of this wonderful feature. 
