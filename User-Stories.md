# User Stories

### Sign up
As an unregistered and unauthorized user, I want be able to sign up as a user with a sign-up form.
When I'm on the /signup page:
* I'd like to be able to enter in my email and password of my choice
* Upon successful completion of the form with valid inputs, I would like to be logged in to the website so I can test out site functionality

When I enter invalid data on the sign-up form:
* I'd like to be notified of any validation errors.
* I'd also like the form to stay pre-populated with the inputs that were valid aside from the password, so I can refill only the sections that had invalid entries

### Log in
As a registered and unauthorized users, I want to be able to log in to the website via a log in form.
When I'm on the /login page:
* I want to be able to enter my email and my password
* Upon successful completion of the form with valid inputs, I would like to be logged in to the website so I can test out site functionality

When I enter invalid data on the log-in form:
* I'd like to be notified of any validation errors.
* I'd also like the form to stay pre-populated with the inputs that were valid aside from the password, so I can refill only the sections that had invalid entries

### Demo User
As an unregistered and unauthorized user, I'd like to find a demo user button on the login page to allow me to visit the site as a guest without signing up or logging in.

When I'm on the /login page:
* Clicking on the Demo User button allows me to access to the site as a normal user.
* By logging in as a Demo user I can test the site functionality without needing to enter any credentials.

### Create Pins
As a logged in user, when I go to /pin-maker:
* I want to be able to create a pin with a title, image and description.
* I want to be able to save my pin to a board

### View Pins
As a logged in user, when I go to /username/pins:
* I am able to see everything that I have pinned from other users.

When I go to /username/created:
* I am able to see all the pins I have created

When I am logged in and go to the home page:
* I am able to see all the pins in existence even if they are created by other users

### Update Pins
As a logged in user, when I go to /username/created:
* I am able to see the pins I've created and upon clicking an edit button on a pin, I am able to update title or description of the pin I've created

### Delete Pins
As a logged in user when I go to /username/pins:
* I am able view my pins and upon clicking a button, be prompted to remove that pin from my list of pins.
When I go to /username/created:
* I also see a list of pins I've created and upon clicking a button, be prompted to delete from existence a certain pin that I've created

### Create Boards
As a logged in user, when I go to /board-maker:
* I want to be able to create a board and give it a name.

### View Boards
As a logged in user, when I go to /username:
* I am able to see all the boards I have created.

When I click on a board:
* I am able to see all the pins I have pinned to that board.

### Update Boards
As a logged in user, when I go to /username:
* I am able to see my boards and click on a button to update the name of my board or it's description

### Delete Boards
As a logged in user When I go to /username/created:
* I am able to click a button to delete a board 

