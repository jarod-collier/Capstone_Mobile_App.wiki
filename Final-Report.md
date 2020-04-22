Prepared by: Jarod Collier, Mazen Ashgar, and Brendan Cronan

# Abstract

Our group spent this past semester building an app from scratch—with no experience in mobile app development—that combines basic functionality from Instagram and Reddit to help bridge some of the gaps in the Christian community. The app is called Curious Mind and the original idea came from talking with Pastor Marin from St. Johns Lutheran about how difficult it is for people to get in touch with their local pastor. When someone signs up for Curious Mind they have to input whether they are a pastor or a normal user as pastor profiles can add local events for people to go to, create a specialized profile page to show their certifications, and add other verified pastors through a unique security code. To make the app ready for deep, life-altering questions, we have given the user options—when posting a question—where they can choose to stay anonymous and if they would like to only allow pastors to comment on the post. Curious Mind also offers a liking feature to show others in the community some of the most top-voted questions. 

Curious Mind has been developed with keeping in mind those who practice Apologetics—the religious discipline of defending religious doctrines through systematic argumentation and discourse. In the app, we hope to see questions such as: “Why would a good God allow evil to exist?”, “Do all religions ultimately point to the same God?”, and “Why does God remain so ‘hidden’?” We envision many users wanting to chime in and add their comments in a way that allows for a sincere dialogue to happen between other users and the pastors. We know that pastors have been trained and already have all of this knowledge in their heads, now we just want to give them the means to share it with the technical world through Curious Mind.

# Introduction

Community members who elect to download Curious Mind will first notice that it is available for both iPhone and Android users. We developed this app using React Native to allow us to write code that would be able to be exported to all mobile platforms. Each phone brand has its differences and when we needed to make sure those platform-specific dependencies worked, React Native allowed for simple if (iOS), else statements to ensure a smooth end-user experience. This idea of crossing over and allowing all platforms to use the app is also how we want the in-app experience to be shaped. Regardless of what Christian denomination the user is—they do not have to even be Christian—we encourage everyone to mix on the app and share their viewpoints from their own societal and cultural backgrounds. Within Christianity, you often hear about other denominations having slightly different views than one’s own and we want Curious Mind to be the medium in which everyone can come together and see those differences while also highlighting their similarities. To create this atmosphere, we are combining React Native’s front-end with Google’s Firebase Database functionality to store all of the information that will be used in Curious Mind. Our database will have three tables to store the posts and their comments, the different types of users, and the events that pastors can create to help organize the community. The entire system organization can be visualized in the following diagram (Figure 1).


![System Overview](https://github.com/jarod-collier/capstone/blob/development/pictures_for_reports/Final%20Report/images/system_setup.png)

_Figure 1: System Overview_

# Curious Mind

### Interactable Cards for Questions

We aimed to find a happy medium for users to post questions that would be somewhere between a full picture and a comment—Instagram—and simply walls of text—Reddit. After searching through the different React Native packages for displaying content, we decided to go with their Shadow Cards package. The shadow cards are clickable and that allows us to show just a preview of the question on the main feed while the rest of the description and the comments for that question are visible upon clicking the question. The screen in Curious Mind that handles all of the questions is the Main Feed screen and it is shown in Figure 2 with some example questions. Also in Figure 2, the first and the fourth post do not say who they are posted by. This feature will be touched on later, but all questions are allowed to be posted anonymously if the user does not want their name attached to the post. Figure 3 shows an example of a thread screen where other people have commented on the original post. We can that the question was posted anonymously and that it has one like and one report on it as well. These features are used to show the community what questions may be most useful to read and then what questions they maybe should avoid. The original question has a comment made by the user “a”.

 ![The Main Feed Screen](https://github.com/jarod-collier/capstone/blob/development/pictures_for_reports/Final%20Report/images/Main_feed.png)

_Figure 2: The Main Feed Screen_

![The Thread Screen](https://github.com/jarod-collier/capstone/blob/development/pictures_for_reports/Final%20Report/images/Thread.png)

_Figure 3: The Thread Screen_

### Creating a New Post

When users have a question to pose to the community, they are welcome to click the second tab at the bottom of Curious Mind to navigate to the “Add a New Post” screen. This screen, shown in Figure 4, has four inputs that are sent to the database—the user’s question, the question’s description, a boolean to determine whether the post should be anonymous, and a boolean to determine whether to allow only pastors to comment. We later check these values stored in the database to determine whether the card on the main feed should display who posted it or whether the thread screen should allow non-pastor users to comment. The “Add comment:” and green “Post” button are removed from the thread screen if the user is not allowed to comment, otherwise it looks the same with the different cards.  

![Add a New Post Screen](https://github.com/jarod-collier/capstone/blob/development/pictures_for_reports/Final%20Report/images/new_post.png)

_Figure 4: Add a New Post Screen_

### Events 

The goal of Curious Mind is to help connect the community to local pastors and other members who want to think deeply about certain aspects of life. In an attempt to achieve that and help people create friendships, we added an Events tab that pastors can use to show when certain get-togethers are happening around their town. We only allow pastors to create events as we do not want the screen filled with all of the clubs or social gatherings that people in the community may be apart of. If someone asks the pastor to post something and the pastor finds it acceptable, then it is allowed for there to be “less official” events on the screen. The Events Screen can be seen in Figure 5 and notice how there is no button to add an event as the current user signed in is not a pastor. When a pastor is signed in, they are able to access the “Add a New Event” screen after clicking on the "Add New Event" button in Figure 6 and that takes them to Figure 7.

![Event Screen](https://github.com/jarod-collier/capstone/blob/development/pictures_for_reports/Final%20Report/images/user_event_screen.png)

_Figure 5: Event Screen_

![Add Event Button](https://github.com/jarod-collier/capstone/blob/development/pictures_for_reports/Final%20Report/images/Event.png)

_Figure 6: Add Event Button_

![Adding an event](https://github.com/jarod-collier/capstone/blob/development/pictures_for_reports/Final%20Report/images/Add_event.png)

_Figure 7: Adding an event_

### Profile Screen

The last tab that Curious Mind offers its users is the profile screen. This shows the user different statistics about their activity in the app and also allows them to put a description of themselves for others to see. When a pastor creates an account, their profile has three extra fields—Preach, Seminary, Pastor Code—to give other people who look at their account more information about where they preach, where they went to seminary, and the pastor code that is needed to sign up other pastors. This pastor code is randomly generated when a pastor signs up and is used to allow pastors to grow Curious Mind by adding other pastors. We do not want anybody to be able to sign up and have the privileges of a pastor, so we thought that the easiest way to determine if someone else is a pastor is to have the pastors themselves make the decision. The only way to see this code is if the pastor is logged in on their own account. Figure 7 shows an example pastor profile with the security code at the bottom. This code is then used by someone going through the pastor signup process as they would need that code once they reach the screen shown in Figure 8.

![Profile Screen](https://github.com/jarod-collier/capstone/blob/development/pictures_for_reports/Final%20Report/images/Profile.png)

_Figure 8: Profile Screen_

![Signing up to be a pastor](https://github.com/jarod-collier/capstone/blob/development/pictures_for_reports/Final%20Report/images/pastor_sec_code.png)

_Figure 9: Signing up to be a pastor_


# Database Implementation

Curious Mind uses Google's Firebase Realtime Database to store and retrieve data. Firebase offers automated authentication and registration of users, as well as database storage for data on the cloud. The database contains 3 primary collections. The "posts" table (Figure ##) for storing posts information, the "events" table (Figure ##) for storing events information, and the "userInfo" table (Figure ##) to store user data (no sensitive data) that can be used throughout the application. The Firebase Cloud Functions is a serverless framework that automatically runs backend code to simplify querying and updating of database content. Moreover, Firebase Rules allows access to data only if the user is authenticated to make the application more secure.

![Posts table](https://github.com/jarod-collier/capstone/blob/development/pictures_for_reports/Final%20Report/images/Post_tree.png)

_Figure 10: Posts table_

![Events table](https://github.com/jarod-collier/capstone/blob/development/pictures_for_reports/Final%20Report/images/events_tree.png)

_Figure 11: Events table_

![User Information table](https://github.com/jarod-collier/capstone/blob/development/pictures_for_reports/Final%20Report/images/userInfo_tree.png)

_Figure 12: User Information table_

# Repository Organization and Management

The main code repository is hosted on a public GitHub repository. Within the repository are directories for the React Native front-end and the Firebase server backend. For the front-end code, the main file that handles calling all of the different files will be the App.js file. It then looks into the Screens/ directory to find all of the different screens that the app needs. We have specific Android and iOS directories to keep track of the platform-specific code that we need for Curious Mind. We use the master branch on GitHub to deploy the app while development branches are used to keep track of temporary changes, updates, or in-progress features. Figure 9 shows the structure of our repository.

![Repository Structure](https://github.com/jarod-collier/capstone/blob/development/pictures_for_reports/Final%20Report/images/dir_structure.png)

_Figure 13: Repository Structure_

# Domain Research

There were many areas of research that we committed to looking into as we started this project. None of us had developed a mobile app so we had to pick a language to write the code in, figure out how to link a database with an app, and learn the requirements it takes to publish an app. 

### Choosing a Language

Determining what language we wanted to write Curious Mind in was a lot harder than we first expected. We spent the first couple of weeks looking into the differences between Xaramin and React Native by creating test projects and following different tutorials. We ended up deciding that React Native’s documentation seemed better and it would be easier to implement the kind of app we were going for. Now that we chose to use React Native, we had to figure out how to get Google’s Firebase Database to link with our code.

### Linking the Database

We had taken a database class but that did not prepare us for the trials of getting the code to be able to send and receive data with Firebase. Luckily, there were many tutorials online to get Firebase linked with React Native and so we had to take a couple of days to sit down and research all of the different ways we could use these two platforms. Way down the road we also had to do considerable research when it came to having Firebase deal with anything state-related in the app. We ran into errors that were not helpful and it took many hours of researching how to use Firebase and an app’s state to find a solution.

### Publishing the App

One of the areas in our domain that we had to research was how to get Curious Mind to the Apple and Android stores. One example is that we overlooked the difficulty of getting the app to have the same thumbnail for both platforms. We had to play around with the different platform code to get the logo to appear properly. We also had zero ideas about how long it would take to publish the app to the different stores. It was not until later in the process that we found out it would only take 24 hours or so to get accepted. 

# Areas of Technical Growth

### Jarod 

I have never created a mobile app before so I could argue that everything about this project was an area of technical growth for me. With that being said, one of the largest areas that I grew in was now understanding how apps have to be configured to work properly. I was primarily tasked with the navigation in the app and so I had to figure out how to transfer the screen certain areas when the user clicked on a button or how to clear variables off of a screen when it was no longer in focus. I never thought that each different screen a user navigated between had to be part of a container of all of the same type of navigation. I now look at apps differently and have so much more respect for the layout and setup of certain apps that appear very flashy and smooth. 

While learning how to connect the backend of the app with the front end, I also grew my abilities to read API and figure out how to apply different functions to code without seeing a close example on a website like StackOverflow. I also had my first experience finding large amounts of outdated code on the internet and so I became very dependent on documentation and I now feel confident to write almost any program as long as there is good documentation.

I wrote or created most of the sprint reports, presentations, and the poster so I believe my technical writing skills have strengthened during the course of this semester. It also has taught me employers may expect from each sprint. 

### Mazen

Like Jarod, I have never created a mobile application before. I tried learning swift recently but 't like the fact that I had to rewrite the whole application to make it work on Android. During this project, I had to learn React Native from scratch, as well as some JavaScript basics. I was mainly tasked with the front end aspect of the app, creating the screens, adding elements to them, styling, and more. I also worked on the logic of retrieving input from the user and displaying different parts of the screen depending on the user type. I certainly can see the complexity in some daily used mobile applications look and layout. The react native community has great packages that make complex elements easier to work with, but the majority of them have poor documentation which made me realize the importance of detailed documentation.

Midway through the project, I started working with the Firebase database to store and retrieve data from the cloud and display it on the screen. Firebase Functions made it easier to retrieve the data and store it automatically, but to display it neatly on the screen I had to learn some of the JavaScript basics like different types of loops and array functions. I truly like Firebase and would probably use it in future projects. 

### Brendan
Similar to my teammates, I have never been near app development and learned a lot of things regarding UI and general app design.  I did have a good amount of experience working with javascript but I have never worked with a React-based framework like react-native.  I had used firebase before for my web applications class and found it easy to use but this app stretched my understanding and ability to use firebase in a big way.  I gained a new appreciation for Firebase and all of the things that you can do with it, especially the read and write rules that they provide a lot of utility for.  I also learned a lot about how to install new packages to an app and the build process.  

Overall, I would say nearly every step of this project has been a significant learning experience for me and I am glad that we stretched our comfort zones and chose to go with something we didn't have a lot of foreknowledge about.

# Software Engineering Code of Ethics and Professional Practice 

### Principle 1: PUBLIC

_1.01. Accept full responsibility for their own work._

We acknowledged that each person’s work was tracked through GitHub commits, their journal, and their work they stated they did in each sprint report. 

### PRINCIPLE 2: CLIENT AND EMPLOYER

_2.02. Not knowingly use software that is obtained or retained either illegally or unethically._

Whenever we found examples online we made sure not to copy it exactly or to try to find the React Native package that would accomplish the same functionality. 

### PRINCIPLE 3: PRODUCT

_3.02. Ensure proper and achievable goals and objectives for any project on which they work or propose._

We had to remember that we only had three members and we each had other commitments as well so we can not compare ourselves to other groups that had four or five-team groups. We made sure to talk about each sprint how much work we would like to accomplish.

### PRINCIPLE 4: JUDGMENT

_4.01. Temper all technical judgments by the need to support and maintain human values._

Even if someone happened to have a merge issue on GitHub or committed something to development that we did not want there, we remembered that we are all human and make mistakes.

### PRINCIPLE 5: MANAGEMENT

_5.12. Not punish anyone for expressing ethical concerns about a project._

If one of us happened to want to take the easy way out of finishing a task that may be unethical, we made sure that even if it took longer to finish, we would not be mad at the person who has us do more work.

### PRINCIPLE 6: PROFESSION 

_6.08. Take responsibility for detecting, correcting, and reporting errors in software and associated documents on which they work._

If we happen to find errors in code that we did not write, we would let the person who wrote the code know and then also try to help them fix it so that we could work together as a team. 

### PRINCIPLE 7: COLLEAGUES

_7.04. Review the work of others in an objective, candid, and properly-documented way._

Whenever we wanted to make commit code to development we would either do a merge request or the person who wrote their code would share their screen on discord and we would go through the changes together to make sure everyone is happy with them.

### PRINCIPLE 8: SELF 

_8.01. Further their knowledge of developments in the analysis, specification, design, development, maintenance, and testing of software and related documents, together with the management of the development process._

Ensuring that we had a good development process was huge so that we would not run over anyone’s code. Every time we had a new feature we would make a new branch on GitHub and whenever we wanted to merge our branch we would follow these steps: pull development, merge development into our just finished branch, fix any possible merge conflicts, commit and push our branch so that there is a trace of the pre-merged code, merge our branch into development, and then push development.

# Teamwork Reflection

We met at least once—virtually over discord or at Mazen’s house—each sprint to ensure that we are all on the same page and would know what work there was to be done. We also tried to stay in relatively frequent communication either through an SMS group chat on our phones or on a discord server that Jarod made for the class. In terms of work, we wanted to make sure that what was assigned every two weeks to a person would be reasonable considering their past willingness to complete issues as well as their skillset. Jarod focused mainly on connecting the database with the front end as he likes to be the man in the middle and read API to figure out how different packages, hooks, and data structures work. Mazen initially started out largely on the front-end and designed much of what the basic backbone of the app looks like and then he shifted over to help Brendan with the database and data transfer. Brendan had taken a web application class and had used Firebase and so we assigned him to figure out how to get information to Firebase and then how to use the information already there for whatever the app needs, such as resetting a user’s password. Therefore, with all of us sticking to these ideals, we were able to create a successful capstone project. By staying organized on GitHub and keeping up with our communication, we believe our teamwork has helped to make Curious Mind the best app it could be.

# Conclusion

Throughout this semester, our team was able to create an app from scratch that will be immediately used in the community. Using React Native and Google’s Firebase database, we are able to provide people in the community a means to connect with local pastors and ask them their opinions on some of the tougher topics that Christians face. We also hope to have had enough foresight that allows users who are not Christian—or simply those who want to keep their identity hidden—a way to use Curious Mind anonymously. Users are able to rest assured knowing that only people other pastors deem as “knowledgeable” are able to have special privileges on the app so that the community can stay as toxic-free as possible. This project is well passed the “proof of concept” point and is ready to be a full-blown app that users can download from their phone’s app store.

### Major Challenges Faced

Throughout the course of development for Curious Mind, our team definitely ran into some major challenges. One of the more prominent challenges was not being able to test code ourselves for both iOS and Android. Mazen was the only one who could work on the iOS side of things while Jarod and Brendan had to work primarily on Android due to their computer and personal cellphone setup. It took us some time to get the styling to look right across the systems as some available options in React Native’s styling package would not show up on one platform but would on the other.

One of the other biggest issues we ran into was controlling the state of the app and updating it without a deliberate pull down of one of the screens. We needed to create classes in order for React Native to sense that the app’s state changed but that caused major issues with navigation. React Native has a very extensive React Navigation doc that we used to move screens within the app, but every example was just using functions. We were able to avoid having to switch to classes until the end of the project when we could not update the value of the likes a question had without pulling down the screen to refresh it. It took Mazen and Jarod close to 30 hours to get everything to work back to normal once they started switching the project structure over to classes. 

Even after dealing with each of these major complications, our estimations each development sprint were pretty accurate. When we ran into a problem that we did not prepare for in the sprint, we simply added another GitHub issue and estimated how long it would take and then continued working. By putting in the time to make sure we understood an issue and how we should attack it to complete it, we were never too overwhelmed and were able to finish most of our issues each sprint.

### Future Work

Although Curious Mind does function as was intended, there is always room for more features. There is a decent chance some of us still work on this app and features we would like to add are having Google Translate integrated into the cards, Google Maps integrated into the events screen, and anything to improve the UI of Curious Mind. We also would consider allowing users to directly message each other on the app if we found plenty of free time to work on it. 

### Keys to Success 

We firmly believe that the curriculum at Grand Valley helped us to prepare for this capstone and really allowed us to excel. At the beginning of the semester, this capstone course focused on GitHub Management, an Agile workflow, and bi-weekly sprint reports. Luckily, many of the courses at Grand Valley already prepared us for this work by exposing us to Git and the Agile framework and then assigning different computer science projects that would be due in two weeks to get us used to that time frame. To achieve success in capstone, groups have to be diligent and committed to doing work each week and not wait until the due date to get started. So often in long term projects, certain sub-checkpoints require other sub-checkpoints to be finished and if one person in the group waits to finish their work, it can put everyone behind. Be thoughtful of other people’s workload but also make sure you are willing to sacrifice your time to give your team the best possible chances at success.

