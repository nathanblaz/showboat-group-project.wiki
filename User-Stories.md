# Users

## Sign-Up

- As an unregistered user, I want to be able to sign up for the website via a sign-up form, either by clicking a button on the splash page and/or from the sign up button on the navbar. Upon click, the button should redirect to the sign-up page.
- When I'm on the sign-up page: 
  - I would like the website to log me in after successful completion and valid submission of the sign-up form so that I can seamlessly access the site's functionality as an authenticated user.
  - Upon successful authentication, I should be directed to an activity page that displays the most recent photos posted by other users.
  - When I enter invalid data on the sign-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries - except my password.
    - So that I can try to login, again, without needing to refill forms that contain valid data.

## Log In / Log Out

- As a registered user, I want to be able to login and logout from the website. When logged in, I want to have access to registered-user-only features.
- I would like to be able to enter my username, email, and password on a clearly laid out form on the login page.
 - When I enter invalid data on the login form:
   - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries - except my password.
- I would like the website to log me in upon successful authentication.
  - Successful authentication occurs when my password hash matches the stored hash.
- I would like to have an easy to access button to log out when on any page and logged in. The button should be an option in a drop down user menu on the navbar.
  - Upon logout, I should be redirected to the home page.

## Demo User

- I would like to have full access like a normal user without having to register or log in, so that I can test features and functionality.
- I would like to have an easy to see and access demo button on the navbar.

## Non-Logged In

- When trying to do things that require authentication like posting or creating photos/albums:
  - I would like to be redirected to sign-up/login page.

# Photos

## Create 

- As a logged in user, I want to be able to upload and post my photos to the website with an easy to see and access "add a photo" button that persists in the navbar and redirects me to the /upload page.
- The upload form will have areas to input a title, description, file upload button / file picker dialog, and a date taken field.
- Upon successful upload, the website will redirect to that individual photo's page, where the photo can be viewed, edited, or deleted.

## View

- As either a logged in or non-logged in user I want to be able to view photos that have been posted to the website.
  - When I am on the activity page:
    - I can view the most recent photos.
      - So that I can see and comment on the photos posted by other users.
- As either a logged in or non-logged in user, I can view a specific photo and the associated comments and tags. I can do this by clicking on a photo on either the activity page, the user page, or the album page. Upon clicking the button I am redirected to that photo's page.
  - So that I can read other user's comments/tags and add my own - as an authenticated user.
- When I am on an individual photo's page, I can view that photo, as well as add it to an album, edit it's details, or delete it by clicking the relevant buttons.

## Update

- As a logged in user, I want to be able to edit details related to my photo and how it is presented.
  - I want an easy to access edit button when I am on the photo's page that will redirect me to the pre-populated upload page for the photo.
    - So that I can fix any errors in my original upload, or edit my caption.
  - Upon successful submission, the website redirects to that photo's page.

## Delete

- As a logged in user, I want to be able to delete my own photos from the website by clicking an easily accessible delete button on the photos' pages.
  - When I am on the individual photo's page:
    - I can click "Delete" to permanently delete a photo I have posted. A modal dialogue prompt will be displayed to confirm that the user wants to delete the photo. Upon confirmation, the website will redirect the user to the user's photos page.

# Albums

## Create

- As a logged in user, I want to be able to create my own photo albums with which to organize my uploaded photos.
- When I am on the albums page:
  - I can click a "create album" button, which will present a modal, where I can input an album's title, description.
  - The album page will be updated with the new album added.

## View

- As a logged in I want to be able to view albums that have been created by myself and others.
- When I am on an album's page:
  - I can view the photos in that album.

## Update

- As a logged in user, I want to be able to edit the contents of my albums.
- When I am on an album's page:
 - I can click an "edit album" button that will present a modal, where I can input the album's title and description.
- When I am on the photos page:
  - I can click an "add to album" button to select from a dropdown of album titles, specifying an album to add the photo to.

## Delete

- As a logged in user, I want to be able to delete my albums.
- When I am on an album's page:
 - I can click a "delete album" button. A modal dialogue prompt will be displayed to confirm that the user wants to delete the album. Upon confirmation, the website will redirect the user to the user's albums page.

# Comments

## Create

- As a logged in user, I want to be able to post a comment. 
  - When I am on an individual photo page:
    - I can compose my comment in a textarea.
    - On submit of comment, the new comment appears in rendered list of comments.

## View

- As either a logged in or non-logged in user I want to be able to view comments that have been posted to photos on the individual photo page.

## Update

- As a logged in user, I want to be able to click an edit button on my own comments.
  - When I am on an individual photo page:
    - Comments I have posted will have an edit button.
      - The edit button renders the textarea autofilled with the comment content.
      - On submit of comment, the edited comment appears in rendered list of comments.

## Delete

- As a logged in user, I want to be able to delete my comments.
  -When I am on an individual photo page:
    - Comments I have posted will have a delete button.

# Tags

## Create

- As a logged in user, I want to be able to tag my photos.
  - When I upload a photo:
    - Tags are an optional field in the form.
  - When I am on an individual photo page:
    - I want to be able to input a new tag into a textfield, which will be added to the photo's tags.

## View

- As either a logged in or non-logged in user I want to be able to view collections of photos by tag.
- When I am on an individual photo's page:
  - I want to see a sidebar that lists the photo's tags.
  - Clicking on a tag in the sidebar will bring me to a page rendering all photos with that tag.

## Update

- As a logged in user, I want to be able to edit the tags that I have applied to photos.
  -This would happen in the photo update user interaction.

## Delete

- Users cannot delete a tag from the database (because it may be in use by other users' photos).
- As a logged in user, I want to be able to remove a tag that I have applied to a photo.
  - While I am updating a photo:
    - I want to be able to remove a tag.