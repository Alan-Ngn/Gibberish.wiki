# Users
***
## Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, first name, last name, admin status and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

## Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log in form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

## Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on the `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

## Demo Admin

* As an unregistered and unauthorized user, I would like an easy to find and clear button on `/login` pages to allow me to visit the site as an admin without signing up or logging in.
  * When I'm on the `/login` pages:
    * I can click on a Demo Admin button to log me in and allow me access as an admin user.
      * So that I can test the site's admin features and functionality without needing to stop and enter credentials.

## Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the log in page.
      * So that I can easily log out to keep my information secure.


***

## Channels

### Viewing Channels
* As a logged in admin, I can view all my created channels on one page
  * When I'm in this page:
    * I can open individual channels
    * I can create new channels
    * I can edit and delete channels
* As a logged in user, I can view all channels I am associated with on the left navigation bar

### Creating Channels
* As a logged in admin, I can create new channels through a form
  * I will need to provide a unqiue title, and a list of registered members
  * I would like the website to redirect me to the channel upon successful completion of the create channel form.
  * When I enter invalid data on the create channel form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries
    * So that I can try again without needing to refill forms I entered valid data into.

### Updating Channels
* As a logged in admin, I can update channels through a form
  * I would like the website to redirect me upon successful completion of the update form.
  * When I enter invalid data on the update channel form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries
    * So that I can try again without needing to refill forms I entered valid data into.

### Delete Channels
* As a logged in admin, I can delete channels
  * I will be prompted to confirm deletion.

***
## Messages

### Viewing Messages
* As a logged in user, I can view messages in all my associated channels with the most recent at the bottom

### Creating Messages
* As a logged in user, I can create messages in all my associated channels.
  * I will not be able push send with an my empty message
  * I can reply directly to other member's messages in my channels

### Edit/Delete Messages
* As a logged in user, I can edit or delete any of the messages I have written
  * The message I plan to change, will be replaced with an edit box area with the original message in place for me to edit.
  * An edit button will appear below for me to accept the changes.





