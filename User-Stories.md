## User Sign In / User Sign Out / User Sign Up

### Sign Up Functionality
As a User, I want to create an account so I can use the website. 

**Acceptance Criteria**
- [ ] A link appears in the splash page to sign up.
- [ ] When clicking the link the user is redirected to a sign up form.
- [ ] After filling out the form and clicking a Submit button an account is created. 
- [ ] The user is redirected to the home page.
- [ ] The user has some indication that the user is now logged in. 

### Login Functionality
As a User, I want to login with my previously created account so I can use the website. 

**Acceptance Criteria**
- [ ] A link/button appears in the navigation for Log In (only when not already logged in)
- [ ] When clicking the link/button the user is redirected to a login form. 
- [ ] After filling out the form with username and password and clicking a Login button the user is logged in.  
- [ ] A message is displayed to the user indicating that the user has successfully logged in (optional) 
- [ ] The user is redirected to an appropriate page (determined by the developer)
- [ ] The user can visually identify they’ve been logged in by having their username displayed in the navigation bar. 


### Logout Functionality Complete
As a Logged In User, I can log out of my account so I can ensure it isn’t used without my permission.
 
**Acceptance Criteria**
- [ ] A link/button appears in the navigation for Log Out (only when logged in)
- [ ] When clicking this button/link the session ends and the user is logged out. 
- [ ] When refreshing the page or traveling to other pages the user does not appear to be logged in 
- [ ] The logged out user can log in with a separate account without issue. 


### Demo Login Functionality Complete
As a Project Manager, I can use a Demo Account so that I can use the application without having to use the signup form.  

**Acceptance Criteria**
- [ ] A link/button appears in the navigation form and/or Login Form titled “Demo Login”  (only when logged out)
- [ ] When clicking this button/link the user is automatically logged in as a Demo User (a previously created account for testing) without the need to fill out the signup/login form. 
- [ ] The user is redirected as if they successfully completed the Log In form.

## Posts

### Create Posts
As a registered user, I want to be able to post a new picture.

**Acceptance Criteria**
- [ ] Users can click on the new post icon at the navigation bar to start creating a post.
- [ ] After filling out the appropriate information, a user can click on the submit button to create the post.

### Read Posts
As a registered user, I want to be able to view recent posts from the users I follow, view a user's post history and view my own posts.

**Acceptance Criteria**
- [ ] Users can go to to the home page upon login where they can view recent posts from the people they follow.
- [ ] Users can go to another user's profile to view their posts.
- [ ] Users can go to their own profile to view their own posts.

### Update Posts
As a registered user, I want to be able to edit a post I created.
- [ ] On their created post, users can click on a button that allows them to post their profile page.
- [ ] After clicking the button, users will see a form where they can edit the description of their post.
- [ ] Users can submit their with the submit button after applying their changes.

### Delete Posts
As a registered user, I want to be able to delete a post I created.
- [ ] On posts that a user creates, users can click on a button that allows them to delete the post.
- [ ] After clicking on the confirmation button, the post will be deleted from the application.

## Comments

### Create Comments
As a registered user, I want to be able to post a new comment on a post.

**Acceptance Criteria**
- [ ] On each post, users can click on the comment input below each post card to start their comment.
- [ ] After filling out the appropriate information, a user can click on the submit button to create the comment.

### Read Comments
As a registered user, I want to be able to view recent posts from the users I follow, view a user's post history and view my own posts.

**Acceptance Criteria**
- [ ] Users can click on a post to view the complete comments on that specific post.

### Delete Posts
As a registered user, I want to be able to delete a comment I created.
- [ ] On the post where the comment is located, users can click on a button next to their comment that allows them to delete the post.
- [ ] After clicking on the confirmation button, the post will be deleted from the post.

## Followers / Following Users

### Follow a User
As a registered user, I want to be able to follow other users.

**Acceptance Criteria**
- [ ] On the user's page that users want to follow, users can click on a button to follow another user.
- [ ] The button will update from "Follow" to "Following."

### Unfollow a User
As a registered user, I want to be able to unfollow other users.

**Acceptance Criteria**
- [ ] On the user's page that users want to follow, users can click on a button to unfollow another user.
- [ ] The button will update from "Following" to "Follow."

## Search

### Search for a User
As a registered user, I want to be able to search for other users.

**Acceptance Criteria**
- [ ] On the search bar, users can input the username they want to look up.
- [ ] A tab under the search bar will appear showing all related results.