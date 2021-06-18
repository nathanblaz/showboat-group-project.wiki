## User Sign-Up

- As an unregistered user, I want to be able to sign up for the website via a sign-up form.
  - When I'm on the home/users/sign-up page: 
    - I would like the website to log me in upon successful completion and valid submission of the sign-up form.
      - So that I can seamlessly access the site's functionality as an authenticated user.
      - Upon successful authentication, I should be directed to an activity page that displays the most recent photos posted by other users.
  - When I enter invalid data on the sign-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries - except my 
      password.
    - So that I can try to login, again, without needing to refill forms that contain valid data.

## User Log In / Log Out

- As a registered user, I want to be able to login and logout from the website. When logged in, I want to have access to registered-user- 
  only features.
 - I would like to be able to enter my username, email, and password on a clearly laid out form.
   - When I enter invalid data on the login form:
     - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries - except my 
      password.
- I would like the website to log me in upon successful authentication.
  - Successful authentication occurs when my password hash matches the stored hash.
- I would like to have an easy to access button to log out.
  - When on any page and logged in. The button should be in the navbar.
  - Upon logout, I should be directed to the home page.

## Demo User

- I would like to have full access like a normal user without having to log in.
- I would like to have an easy to see and access button to become a demo user.
  - So that I can test features and functionality without having to register.

## Not Logged In

- When trying to do things that require authentication like posting or creating photos/albums:
  - I would like to be redirected to sign-up/login page.

## Photos

- As a logged in user, I want to be able to upload and post my photos to the website with an easy to see and access "add a photo" button 
  that appears in the navbar and redirects me to the /upload page.
- As either a logged in or non-logged in user I want to be able to view photos that have been posted to the website.
- As a logged in user, I want to be able to edit details related to my photo and how it is presented.
- As a logged in user, I want to be able to delete my own photos from the website.

## Albums

- As a logged in user, I want to be able to create my own photo albums with which to organize my uploaded photos.
- As either a logged in or non-logged in user I want to be able to view albums that have been created by myself and others.
- As a logged in user, I want to be able to edit the contents of my albums.
- As a logged in user, I want to be able to delete my albums.

## Comments

- As a logged in user, I want to be able to post comments to photos.
- As either a logged in or non-logged in user I want to be able to view comments that have been posted to photos.
- As a logged in user, I want to be able to edit the comments that I have posted to photos.
- As a logged in user, I want to be able to delete my comments from photos.

## Tags

- As a logged in user, I want to be able to apply tags to photos.
- As either a logged in or non-logged in user I want to be able to view collections of photos by tag.
- As a logged in user, I want to be able to edit the tags that I have applied to photos.
- As a logged in user, I want to be able to delete tags that I have applied from photos.