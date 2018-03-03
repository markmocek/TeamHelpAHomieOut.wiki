Welcome to the TeamHelpAHomieOut wiki!

# Name: Help a Homie Out 

## Team: 
* Mark Mocek, Project Manager 
   * Email: mmocek@csumb.edu
   * Github: https://github.com/markmocek
   * Slack: [@MarkMocek](https://slack.com/)
* Zachary Strader, Chief Software Architect 
   * Email: zstrader@csumb.edu
   * Github: https://github.com/ZStrader
   * Slack: [@ZStrader](https://slack.com/)
* Shaikh Sultani, Chief System Manager/ Release Manager 
   * Email: ssultani@csumb.edu
   * Github: https://github.com/shsultani
   * Slack: [@ssultani](https://slack.com/)
* Yang Jing, QA Manager 
   * Email: yjing@csumb.edu
   * Github: https://github.com/jingyang1991
   * Slack: [@Yang Jing](https://slack.com/)

## Deliverables: 
We plan to make a community based application that focus on bringing useful information to CSUMB students. This information will take the form of location based food options that factor the user's current location and the distance to the restaurant. The application give a list of places coupled with walking or driving distance and omit the restaurants that will close before the user has a chance to arrive at them. The application would also include the ability to store inventory of a user's personal items. Other users will then be able to browse through those items and borrow them.

## Motivation: 
As college students are stereotypically seen as starving, we thought of a website that will help students find food in the area of the campus to go and eat that will still allow for textbook purchases. Most students don't usually have access to cars, so walking is a main way for transportation. So finding a great place to eat, that will not break the bank, and is easily accessible is key to many students. 

## Approach and Technologies:
* Development Environment: Cloud9 
   * With AngularJs support in Cloud9, Cloud9 will be our main development environment. 
* Platform: Heroku 
   * Heroku cloud platform services will be used, as its services supposrts the programming language we will be using to reply our website.  
* Version Control: Github 
   * Github will be used as our version control for our code management within the team. But it will also host our Project Management. 
* AngularJS, Node.js, JavaScript
   * AngularJS will work as our frontend of the website. 
   * Node.JS, and JavaScript will serve as the backend language, since it works well with AngularJS
* Database: MySQL 
   * Data storage for the site will be made using MySQL. Most our developers are most familiar with this service. 
* API: Yelp, facebook login, google maps
   * Yelp api will serve our purposes of finding local food location to the website. 
   * facebook login for user login. 
   * Google maps api will allow us to use the data of maps to help the user find the places much easier. 

## System Overview:
![](https://i.imgur.com/GwDubP9.png?1)

## Dependencies and Risks:
Our application is dependent on the information given from the various APIs we pull from to generate the data necessary to make the application useful. This makes any issues with those APIs detrimental to our project. A small hurdle that the group may have is that while we are all familiar with the various technologies that we plan to employ, we are not all proficient in those technologies and may have a slightly slower start.

## Milestones: 
  * M1 - First we would get the base API for Yelp and location services working. We need the application to be able to 
       send a query to the Yelp API and then pull the user's relative location. The location service API will then need to 
       map the distance between the user and the selected location given by the Yelp API.
  * M2 - The second big milestone would be setting up the login API and database. This stage would be solidifying the 
       user's individual experience. By setting up the database and login we can customize the user's experience with 
       individual setting and keep relevant information.
  * M3 - The last milestone would be connectivity between the users. Bringing the functions of the application to a more 
       community focused experience instead of a solitary one. We would implement a way to group up users by location or 
       by other relations and give them access to public information given by the other users.

# User Stories:
# 1. As a user, I should be able to login to my account by using my account name and password. If I don't have an account, I can create a new account.
  * Two text field for user to type in user name and password.
  * A button for log in called "Log In"
  * A button for sign up called "Sign Up now!"
# 2. As a user, if I don't want to create an account for this website, I can use third party authentication to log in.
  * A button for third party authentication called "Log in with Google account"
  * An other button for Facebook account called "Log in with Facebook account"
  * If user choose to use third party authentication, user will be redirected to third website. After the authentication is successfully done, user will be redirected back to the main page.
# 3. On the main page, there is a tab for user profile. User can click on it and go to a separate page for user's profile. Then, user can add image for their account icon and add some descriptions about himself/herself.
  * A tab on the main page to click on, and it redirect to user's profile page.
  * In the profile page, a button can be clicked to add user's account icon photo.
  * In the profile page, there is a text field for user to type in and a save button for user to save the self description.
# 4. On the main page, an interactive Map View is presented at the middle. The current view of the map should be the user's current location.
  * When the user logged in, the Map View will show user's current location.
  * User can drag, click and zoom in the Map View.
# 5. A search bar for user to search for places they want to go. After user typed in the place and hit enter, a list of the results will be shown on the page.
  * User can type in the search bar to find where they want to go.
  * After user hit enter, the request will be handled and a list of the results will be presented on the web page.
# 6. 