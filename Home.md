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