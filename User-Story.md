# User
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
* When I'm on the /signup page:
    +  I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    +  I would like the website to log me in upon successful completion of the sign-up form.
    + So that I can seamlessly access the site's functionality
* When I enter invalid data on the sign up form:
    + I would like the website to inform me which part of the input is invalid and how to fix them. So I can try again and refill the form with valid inputs.
* For log-in:
  + I would like to be able to enter my email and password on a clearly laid out form.
  + I would like the webiste to log me in upon succesfful completion of the sign-up form.
  + I would like the website to inform me when I enter invalid email or password so that I can fix my input.

* With my newly created account, I can log in. If I do not wish to sign up, I can log in as a guest (Demo User).
* If I wish to log out from my account or switch to a different account, I can easily find a log out button in the navigation bar and securely log out of my account which will redirect me back to the home page.

***

# Routes
* As a logged in user, I want to be able to create new routes by using Google Map window in the website. To create new route, I want it to be easy and simple, by drag and drop the pin on the map.
   + When I'm on /routes/create page, I want to see a simple and easy to navigate form so I can fill in all the inputs to create a new route.
   + I want the website to tell me if I fill in any invalidate data and submit my form to create new routes.
   + After submitting, I want to be redirect to that routes/:id page to view my route.
  
* As a logged in user, I want to be able to edit my previously created routes.
* As a logged in user, I want to be able to view all the the routes by others based on location and all my previous routes.
* If I'm not logged in, I still want to be able to see other people's routes.
* As a logged in user, I want to be able to delete my routes.
* When I'm on the /routes/:id page, I want to be able to see all the stats and extra details of that route, such as average time to complete, is it beginner-friendly, any warnings etc ...

***
# WorkOuts
* As a logged in user, I want to be able to create new workouts with start time, end time, type of workouts, type of equipment, pick a specific routes and upload photos of my workouts.
   + When I'm on /workouts/create page, I want to see a simple and easy to navigate form so I can fill in all the inputs to create a new workouts.
   + I want the website to tell me if I fill in any invalidate data and submit my form to create new workouts.
   + After submitting, I want to be redirect to that /workouts/:id page to view my workouts.

* I want to be able to edit my workouts sessions.
* I want to be able to view my previous workouts sessions as well as other's.
* I want to be able to delete my workout sessions.
* If I'm not logged in, I want to still be able to see other people workout sessions. 
* When I'm on the /workouts/:id page, I want to be able to see all the stats and extra details of that work out session, including: equipments, conditions, beginner-friendly options etc ...

***

# Comments
* As a logged in user or not logged in user, I can view comments on my workouts as well as other people's workout.
* As a logged in user, I can create and update my comments.
* As a logged in user, I can view all the comments by other people.
* As a logged in user, I can delete my comments.

***
# Posts
* As a logged in user, I want to be able to write a diary/post about my workout journey or a new route I discoverd.
* As a logged in user, I want to be able to connect my routes/workout to this posts and add photos to this.
* As a logged in user, I want to be able to edit my posts.
* As a logged in user, I want to be able to delete my posts.
* When I'm not logged in, I want to still be able to see all other's people posts and the routes/workouts related to that posts.