### Team St. Johns
**Jarod Collier, Mazen Ashgar, Brendan Cronan**

# Overview 
Team St. Johns looks to build an interactive forum app that connects the Christian community around the clock. Using React Nativ’s tools and frameworks, we are creating an Instagram-like app that has a main scrolling page, a page to add a post, a resources tab, and a user’s profile page. By utilizing Google Firebase’s database, we can keep track of users and their questions to provide an experience where answers are based and sorted on user privilege. The purpose of this sorting is to emphasize responses from a pastor so that another user does not have to go searching for the “top-rated answer.”

# Languages

The main app interface will be built using Javascript code and other libraries supported by the React Native framework. React Native unofficially bundles many of its processes with Redux and so this project will incorporate languages that are used to work properly with these different frameworks. Node.js will be used for the runtime environment to build the code needed for the app.

# Frameworks, Libraries, and APIs

As the research underwent to figure out how to make the best cross-platform app, the choice became clear that Team St. Johns should look to build the app using React Native as a framework. The goal has been to write one code base but be able to have the app on iOS and android as the community of people this app is trying to reach will likely all have different phones. React Native allows for creating native-style apps all while using JavaScript as the one common language. React Native apps do not have to entirely be recompiled every time there is an update for them in the app store. Rather, it is able to locate the changed JavaScript code and then, when the app is launched on the physical device, it downloads and compiles that code to the app. This will allow us to update the app instantly without having to submit it to the App Store. 

The Node.js and watchman libraries will be used to rebuild and determine what files have changed whenever the team is editing the app. It is also developed by Facebook, just as React Native is, and so they should be able to mesh well to allow the team to make updates to the app easily. Redux will also likely be used to help track changes in the application state to allow a shared data layer of code and it will help to organize the project. Lastly, the Platform module will be used extensively as it will allow the team to determine which operating system the user is on and then show the correct code accordingly. The Platform library comes from React Native and has a property called “OS” that will allow for as little duplication of code as possible. 

# Code Repository Organization

Our main code repository will be hosted on a public GitHub repository. Within the repository will be the Firebase server code and the front-end React Native code. Each of these directories will contain subdirectories for each component of the application. As seen in Figure 1, within the subdirectory of the app itself, there will be sections for the iOS code and the android code. Much of the data layer will be shared, but there will have to be different parts of the code dedicated to each operating system to make the app look like it was built natively for each OS. 


![alt text](https://github.com/jarod-collier/capstone/blob/master/pictures_for_reports/tree_structure.png "tree structure")

**Figure 1: Sample Repository Structure**


# Preliminary Database Structure

Our system’s database will be run on Google’s Firebase Realtime DB service.  This service will enable us to implement authentication, user permissions, file hosting (if needed) and real-time updates all in a simple API to allow the app to work seamlessly with many users.  Hosting the questions and responses on the database as well as user profile information will allow a simple fetch and display process that enables us to focus on user experience and ease of use.  The database will be structured like so:
1. A user authentication/profile database for tracking interactions within the app such as posts made, posts commented on, and reputation score. The privileged users will have added keys such as a security code, description, where they went to seminary, and where they preach at.
2. A database for each question that has answers as elements along with references to their respective user’s profile.
3. An events database that keeps track of all of the local events that are happening in the community.

We plan to add more functionality if the need arises but this should cover much of the base functionality for our app.

# System Organization

The system architecture of how this mobile app will be organized is simple. In a client/server technique, this app will communicate with multiple instances of databases to retrieve information and display it to the user. All the questions, responses, user information, and events will be stored in their respective databases. The app will need an internet connection to communicate with the Firebase servers. The user interface is the core of this app. The user will interact with the interface and the app will load the contents of the screens from the database related to that screen. 

![alt text](https://github.com/jarod-collier/capstone/blob/master/pictures_for_reports/System%20Orangization.png "System Organization")

**Figure 2: System Overview**

# Development

The mobile app will be developed locally and hosted on the remote repository on git. The database will be hosted on the Firebase servers. The Feature Branch Workflow will be used to maintain flexibility in the repository. Testing will be done manually on the app and will be performed after each completed stage and feature throughout the development of the app.

# Non-Trivial Requirements

**Differentiated User Permissions**

There will be code implemented in Javascript that only allows certain actions to be taken based on the type of user that one is. A pastor will have the highest level of permissions and will be able to comment, create questions, post events, and invite other pastors to use the app. A normal user will be able to create questions as well and then it is up to them who they allow responding to their question. They will also be able to request that an event is added to the events page and a pastor can confirm or deny it. The purpose of the differentiated user permissions is to prevent possible toxicity within the community.

**The ability for new user to become a verified Pastor account**

As the community grows, it may be hard for one pastor to keep up with everything going on. Also, it is always nice to hear different perspectives from other educated individuals. The goal is to have a huge user base, but it needs to stay within the confines of what the app will be built for. Allowing pastors to invite other pastors that they know to get involved in the app will help the app to be self-maintained and grow from within itself to have a wholesome community.

**Create Posts**

The purpose of the app is to connect pastors and members of the community together so that they can all talk together and do not have to wait until Sunday or some other event to ask their questions. To solve this issue, any user is able to create a post on the app and they can ask the community whatever is on their mind. When a post is created, the user will have two options - create the post anonymously and/or only allow the pastor to respond. All posts will have four features within them and they are to comment, translate, like, and report the post. As previously mentioned, the comments are up to the creator on who can comment, the translating ability is for a future feature that will allow for multiple languages of input to be processed, the liking ability is to allow other users to give feedback on the answers, and then the reporting functionality of the posts is to help prevent improper posts from being put on the main page. 

**Track user engagement**

User engagement is an important feature to have in the app as there are many people in the community who may have a very knowledgeable background but who may not necessarily be pastors. If say, someone has studied theology and apologetics and is able to answer wisely, the goal is to give that user a score that shows that they have answered many questions which should give them a better reputation. The hope then is that whoever posts a question, they can have confidence that these other highly reputable users know what they are talking about.

**Keep the community up to date with events**

There is an events tab on the app that is intended to be a place where pastors can post about community events that they believe people would enjoy coming out to. The main page with all of the questions on the app connects the community in a thought-provoking way and so the events page is meant to connect the community with events that they can all congregate at. For example, a Pastor can post when their church service is, a user can request to post about an apologetics club meeting, or a pastor can post an event for a bible study. All of these serve to unite the community both mentally and with actual events to go to. 

**Editable Profiles**

As with any app that supports user profiles, it is necessary to allow the user to change their profile after they have created it. If the user changes emails or would like their description about themselves to change, there is no reason that they should not be able to update it. The user will also be able to change their profile picture as much as they would like as well to allow others to know who they are. 

# Storyboards

When the user downloads the app they will be brought to the login screen as shown in Figure 3.

![alt text](https://github.com/jarod-collier/capstone/blob/master/pictures_for_reports/1.png "Login Screen")

**Figure 3: Login screen**

If the user is a returning user, they can simply log in with their username and password. Upon successful login, the app will take them to the main page. However, if the user is new, they will have to sign up. Clicking on the sign-up button will take them to the user type page shown in Figure 4. 

![alt text](https://github.com/jarod-collier/capstone/blob/master/pictures_for_reports/2.png "User Type Screen")

**Figure 4: User type screen**

The user type page determines is the user signing up is a regular user or a pastor, in which the pastor user has more privileges than the regular user. Anyone can sign up as a regular user, but a pastor user needs a pre-generated security code to verify pastors so that there is a network of trusted pastors in the app. This will ensure that the pastors are actively communicating with each other as the only way this new pastor will be able to get the code will be if they ask an already registered pastor. The app will prompt for the security code upon clicking the pastor option, which is shown in Figure 5.

![alt text](https://github.com/jarod-collier/capstone/blob/master/pictures_for_reports/3.png "Security Code")

**Figure 5: The app prompts for a security code to register a new pastor user**

Upon a successful security code input, the user will be brought to the user information data input. This page is the same for a pastor user or a regular user, except that the user has more information that they can provide. The user information data input for both types of users is shown in Figure 6.

![alt text](https://github.com/jarod-collier/capstone/blob/master/pictures_for_reports/4.png "Data Input Screen")

**Figure 6: User information data input screen**

After the user successfully signs up, the user will be able to access the main feed where the recent posts will be shown. Users can respond, like, and report posts. Figure 7 shows the main feed screen. An optional feature is also shown on this prototype, which is the translation button.

![alt text](https://github.com/jarod-collier/capstone/blob/master/pictures_for_reports/5.png "Main Feed")

**Figure 7: The main feed screen**

To display the full thread of a specific question, the user would have to click on the question box, and that will bring them to that thread’s screen. The thread screen contains the full question and the responses. Figure 8 shows an example of a question thread screen.

![alt text](https://github.com/jarod-collier/capstone/blob/master/pictures_for_reports/6.png "Threads")

**Figure 8: A sample of a thread screen**

Users can create new posts by click on the “+” sign that is on the navigation menu at the bottom of the screen. Figure 9 shows the new post creation screen.

![alt text](https://github.com/jarod-collier/capstone/blob/master/pictures_for_reports/7.png "Creating a post")

**Figure 9: Creating a new post screen**

The navigation menu also has a calendar icon that will bring users to relevant events happening near them. Figure 10 shows the events screen.

![alt text](https://github.com/jarod-collier/capstone/blob/master/pictures_for_reports/8.png "Events Screen")

**Figure 10: Events screen**

Users can view and modify their profiles. The user icon on the navigation menu will bring users to their profiles. Figure 11 shows examples of both types of user profiles.

![alt text](https://github.com/jarod-collier/capstone/blob/master/pictures_for_reports/9.png "Profile Screen")

**Figure 11: Profile screen**

This is a preliminary low fidelity prototype of what the app will include. Further development and features might be added as the project progresses. 

# Division of Labor

The way that team St. Johns plans to divide the labor is by using a Model (Brendan), View (Mazen), and Controller (Jarod) software design pattern. Of course, as with any project, everyone will need to be aware of what each person is doing and will more than likely help with tasks in each of the different subsections. The model is responsible for managing the data of the application and thus, Brendan suits that role well as he has experience using Google Firebase as a way to store data. He will be able to integrate the database and query it properly. Mazen will be useful as the main developer handling the view as it is how the data is presented. He has taken a user-experience and design course and will be able to make sure the user has a proper time interacting with the app. The controller is where the app responds to user input and performs actions based on the data received and Jarod has a lot of experience dealing with REST APIs from his internship and he will be able to manipulate the data well. Everyone plans to get familiar with the React Native framework to build the front end and work on creating an app that functions smoothly.

# Work Policies

As mentioned previously, Team St. Johns will use git to keep track of all work done on this project. There will be a master branch that will be for the final product and it will be updated after every sprint is completed in an attempt to say, “this is Team St. John’s functioning app at this point in time.” Other branches on GitHub that will be used will be development branches for local changes to be accessed by each team member. The main development branch will be pulled from before any work is to be done in order to keep everyone up to date. If a team member wishes to test out a new feature, they will create their own branch off of the development branch and they will be welcome to push that so the other team members can try the feature to determine if they would like it to be added to the main development branch. The plan is for each commit to have fully functioning front end code using the react native framework. The only exception to this rule will be if one of the team members is having trouble with a feature and they would like help and so that team members can push to their own branch and then have another team member pull it down to help out.

# Test Plan

As with any successful app, Team St. Johns plans to write Unit and System tests to cover all functionality of the app as it is created. With each new feature committed to the main development branch, there should be some accompanying unit tests to ensure that it works cross-platform on both iOS and android operating systems. When each sprint is completed, there will also be system tests that test the app as a whole to make sure everything works smoothly. The goal is to verify the functionality of both front-end and server features when each sprint is completed so that the team can go into the next sprint fully ready to work on those sprint’s tasks.

# Deliverables and Milestones

## Sprint 1

Research into getting React Native set up on everyone’s machines to begin the creation of the app.

Creation of the four basic front end pages for the app using a react native framework.

A basic linking of Google Firebase to the app to store all of the data the app requires.

Establishing the three main tables of information for the app on Google Firebase.

Create a basic cross-platform code to get started on an iOS and Android app.



## Sprint 2

**Our team expects to compile a more extensive list of Sprint 2 components as we progress through Sprint 1.**

Have the four main pages built with a smooth appearance as far as the front-end goes.

Ability to post and have it saved to the database and appear on the app. 

The functionality of having different registered users be able to show up differently on the app.

Keep track of users who post (if they do not do it anonymously) and give them a reputation score.

Allow for the creation of events on the Events tab from privileged users.


## Sprint 3

**Our team expects to compile a more extensive list of Sprint 3 components as we progress through Sprint 1 and Sprint 2.**

Allow for comments to be made on posts.

Create a keyword search functionality that takes the user to a new screen or filters out questions with whatever they are searching for.

Only allow other pastors to create an account if they have the code from a current pastor.

Finalize posting ability to give the user options to do it anonymously or only allow pastors to respond. 

Provide the user with the ability to change their information on their profile page.
