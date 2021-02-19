# User Stories

## Login

As an **unauthorized user**, I want to **be able to login to the website via
a form**, so that I can **access my private information**.

### Questions

- Will the user enter a username or an email address to login?
  - User will login via email and password
- What routes should we use for login?
  - User will login via `/login` route
- Where should the user be redirected after login?
  - User will be redirected to the `/` homepage
- Will we allow OAuth authentication via a third party?
  - Not yet -- maybe in a future story
- What happens if the user doesn't exist yet?
  - Display the message ```Invalid Login :( please try again.```
- What happens if the user enters the wrong password?
  - Display the message ```Invalid Login :( please try again.```


### Acceptance Criteria

1. **Given** that I'm a logged-out user and
   - **When** I'm on the `/login` route
   - **Then** there will be a login form with an email and password field and a
     "Login" button to submit the form.
2. **When** I try to fill out the form with an invalid email and password
   combination and press Enter or press the "Login" button
   - **Then** at the top of the form, I will see a red message
     `Invalid Login :( please try again.`
3. **When** I try to fill out the form with an email that doesn't exist in the
   system and press Enter or press the "Login" button
   - **Then** at the top of the form, I will see a red message
     `Invalid Login :( please try again.`
4. **When** I try to fill out the form with a valid email and password and press
   press Enter or press the "Login" button
   - **Then** I will be redirected to the homepage at the `/` route.
5. **Given** that I am a logged-in user
   - **When** I refresh the homepage at the `/` route
   - **Then** I will still be logged in
6. **Given** that I am a logged-out user
   - **When** I try to navigate to the homepage at the `/` route
   - **Then** I will be redirected to the `/login` route

## Signup

As an **unauthorized user**, I want to **be able to sign up for the website
via a signup form**, so that I can **access Airgng**.

### Questions

- Will the user enter a username and an email address to signup?
- Will we confirm their password during signup?
- What routes should we use for signup?
- Where should the user be redirected after signup?
- Will we allow OAuth authentication via a third party?
- What happens if the user with the username or email already exists?
- What happens if the user enters the wrong password confirmation?

### Acceptance Criteria

1. **Given** that I'm a user who has not signed up yet and
   - **When** I'm on the `/signup` route
   - **Then** there will be a signup form with an email, username, and password
     field and a "Sign Up" button to submit the form.
2. **When** I try to fill out the form with an email or username that already
   exists with a valid password and press Enter or press the "Sign Up" button
   - **Then** at the top of the form, I will see a red message
     `User with that email or username already exists.`
3. **When** I try to fill out the form with a password shorter than 6 characters
   and press Enter or press the "Sign Up" button
   - **Then** at the top of the form, I will see a red message
     `Password must be at least 6 characters long.`
3. **When** I try to fill out the form with a valid email, username, and
   password and press Enter or press the "Sign Up" button
   - **Then** I will be redirected to the homepage at the `/` route.
4. **Given** that I am a user that just signed up
   - **When** I refresh the homepage at the `/` route
   - **Then** I will still be logged in

## Aircraft Services

As a **logged-out user**, I want to **see all the aircraft services as a grid on the homepage**, so that I can **navigate more easily to the service I am interested in**.

### Aircraft Services Questions

- Who will be able to search services?
  - Everyone regardless of authentication.
- What route will be use for Services?
  - The route would be /home to get to the activity page.
- How will the services look on the page?
  - The services will be displayed in a column grid with an image and a title/subheading/review count.

### Aircraft Services Acceptance Criteria

1. **Given** that I am a user on the site

   - **When** I want to find a service
   - **Then** I will use the home page to navigate to the service I am interested in

2. **Given** that I am a user on the site

   - **When** I want to find a service by location or name
   - **Then** I will use the search feature

3. **Given** that I am a user on the site
   - **When** a service page is opened
   - **Then** it will display the service title, the images of the service, the description, and all user reviews.

## Reviews

As a **logged-in user**, I want to **leave a review on an activity**, so that I can **share my opinion on the activity.**

As a **unauthenticated user**, I want to **view the reviews of other users**, so that I can **read other people's experiences**.

### Review Questions

- Can any user leave a review?
  - Only logged-in users are able to leave a review.
- What happens if an unauthenticated user tries to leave a review?
  - The form is not available until a user is logged in.
- Can any user see a review?
  - Yes, all users have access to this functionality
- How does a logged-in user leave a review?
  - There will be a form for the user to fill out and a submit button.
- Can the user make more than one review per ativity?
  - No the user can leave one review per activity.
- How will a user know that the comment has been submitted?
  - An AJAX call will be made and a review will be displayed under the comment.

### Review Acceptance Criteria

1. **Given** that I am an unauthenticated user on the site

   - **When** I want to leave a review on an activity
   - **Then** I must sign up or log in

2. **Given** that I am a logged-in user on the site

   - **When** I want to leave a review on an activity
   - **Then** I can fill in the form on the activity page and click submit when the review has been written

3. **Given** that I am a logged-in user on the site
   - **When** I have typed a review and clicked submit
   - **Then** the reply will appear in the reviews thread

