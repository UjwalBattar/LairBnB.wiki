# Component Hierarchy with Wireframe

## General

* `Root`
  * `App`
    * `NavBar`
    * `MainPage` (All other components are rendered here)
    * `Footer`

## Navbar

* `NavBar`
  * Logo(link to home)
  * Search bar
    * state `ui`
    * `ListingSearchIndexContainer` + `ListingSearchIndex`
    * Components
      * `ListingSearchIndexItem`
  * Sign In/ Sign Ups (link/modal)
  * Demo (link/modal)

## Footer

* About Us
* LinkedIn
* GitHub
* Email
* "Copyright"

## Landing Page/Main

* "/"
* Image background (looping/changing)
  * Search bar (in the middle of image container)
* Explore container
  * 3 categories (by location?)
* Listings Index
  * Listings container
    ![Splash Page](https://i.imgur.com/8DMScde.png)

## Listings Index

* `ListingsIndexContainer`
  * Listings
* `Map Container`
  <!-- * If logged in -->

![Category Page](https://i.imgur.com/Kulhpix.png)

## Listing Show Page

* Listing show container
  * Able to scroll through more images
  * Listings show (image/s))
  * Listings Description Component
    * Offerings overview
    * Amenities
    * Rules
* Reviews Container
  * Reviews show
  * Reviews Form
* Booking Form Container
  * Simple request to book form
* Map Container
  * Map Component
    ![Listing Show Page](https://i.imgur.com/i7HZPHN.png)

## Login Modal Component

* Login/Session Form Container
  * Email
  * Password
  * Login Button
  * Link to sign up

![Login Form(Modal)](https://i.imgur.com/9wL8k9A.png)

## Sign Up Modal

* Email
* Username
* First Name
* Last Name
* Create A Password
* Sign Up Button
* Link to login

![Sign Up Form](https://i.imgur.com/sjywvak.png)
