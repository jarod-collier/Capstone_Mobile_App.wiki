# Sprint 4 Report

**Prepared by: Jarod Collier, Mazen Ashgar, and Brendan Cronan**

## Introduction

Our group, Team St. Johns, has been continually developing an app to help bring those in the religious community together. We have spoken with Pastor Marin and others from St. Johns and they approve of what we have so far for the app. Our solution is to create a cross-platform app that will act in a similar fashion as Instagram where there are four main tabs at the bottom that allow the user to navigate to different areas within the app. Each of us will have our hands in all of the pages, but as far as our interests go, Mazen will be working on the UI for all of the pages and connecting it with the database, Jarod will be working to make sure that each screen functions and navigates properly as what is normally expected of from an app, while Brendan will be working on handling users who forget their passwords and how to relate that to the database. 

In this report, we describe the intended progress, progress reflection, and problems encountered in Sprint 4 and the projected progress for Sprint 5.

## Intended Progress

Jarod’s intentions for Sprint 4 were to ensure that the navigation within the app would flow seamlessly so that Curious Minds would start to feel like a real app. He wanted to mirror Instagram’s set up as much as possible as their app is widely loved. To get to that point meant that Jarod intended to learn how to nest navigation using React Native so that there could be multiple levels of transitions. Jarod also had a goal to make each of the screens work as well.

As for Mazen, the plan for Sprint 4 was to finish developing the reminder screens from the low fidelity prototype. The screens to be developed are events, add event, profile, and post thread. For the events screen, add event would have to be developed and linked to the database first. Then connecting the events screen to read events data from the database. As for the profile screen, the sign-up screen needed to be linked to the database before fetching the data when the profile screen renders. The main feed screen needed to be delayed to allow the posts data to be fetched from the database before rendering. Finally, the logo was received from the graphic designer and needed to be added to the app.   

Brendan intended to finalize the implementation of the user profile in the database.  Trying to ensure that the information could be easily pulled/pushed to the database and that user sign-in data persisted across the app's pages.  In addition, The sign in and sign up functionality was intended to be refactored now that the screen navigation is fully functional.

## Progress Reflection

To date, Jarod did figure out how to get nested navigation to work. The app now allows for multiple different routes to take place. If the user provides the correct username and password (functionality created by Mazen), then the app will route to the app’s main screen that has the four tabs at the bottom. If it is the user’s first time on the app, then they will have to go through the signup process, which is multiple screens, and then once they click the “signup” button, they will be brought to the app’s main screen. Jarod also figured out how to make it so that the screens knew whether they were currently in use or not. React Native uses the terms “focused” and “blurred” for whether the user is on that current screen. This is useful for many reasons, but the main one that Jarod worked on was that when a user adds a new post, the information and checkboxes that they chose for that post now do not stay there if the user navigates back to the new post screen. 

Mazen has added the logo to the app. Fixed the delay issue in the main feed screen to allow the data in the database to be fetched before rendering. He also added a refresh functionality to the main feed screen. The events screen was developed, with an add event button being visible only to pastor users, as well as the add event screen. Mazen had to complete the user sign-up process to store users' information in the database before developing the profile screen for the screen to have the current user's information displayed. 

Brendan was able to finish all of the tasks he set out to do.  The user profile information was correctly stored and retrieved while the actual user information was made to be persistent outside just the sign-in page.  Additionally, now that other tasks have been completed relating to navigation, he was able to insert the sign-in/sign-up logic to be fully functional within the context of the app.  

## Problems Encountered

Jarod seemed to run into more walls when it came to making the nested navigation work. There were a whole bunch of examples that were using an old version of React Native’s “React Navigation” library. To add to the issues, the error messages that the phone emulator would give back would be very generic and it was quite tedious to track down how to get the “React Navigation” library to work. Jarod eventually found a nice link on React Native’s docks that spoke exactly about upgrading from version 4.X to 5.X. He ran into more versioning issues later on as well but using the website he was able to figure out how to handle the issues substantially faster.

Mazen had problems with the screens rendering before the data is fetched from the database, which would render nothing. the issue was that the program was working concurrently where it would call the read from database function and render the screen at the same time. Mazen learned that react native has "async" functions which add a promise that it would wait for that specific function to return first before moving on with the rest of the code, which he implemented on the screens that fetch data from the database. He also had a delay in developing the profile screen because the user information was not stored in the database. 

Brendan ran into a few problems with trying to ensure that signing in unsuccessfully would not overwrite the information anyways but with some collaboration, it was figured out shortly.  Other than that, it was mostly researching the proper ways to do store user data and to make the user data global.

## Projected Progress

In terms of what Jarod is looking to do in the next sprint, he plans to work closely with Mazen to create the functionality of multi-leveled threads for the questions. The goal is that the main feed will only show a preview of the question, similar to an email on someone’s phone, and then once the user clicks on it then it will take them to a screen that focuses only on that question. Jarod also wants to make the icons on the main feed go to different screens that will allow the user to perform the requested function. He also intends to add some color to the app to make it look nicer.

Mazen will work on developing the post thread screen and allow comments on the questions and keep track of them. He also intends to continue working on the main feed screen with Jarod to have its full functionality. The main feed screen has icons and cards that are clickable, however, as of now clicking them only sends an alert to the user. Moreover, he aims to validate pastor security codes before allowing a pastor to sign-up. 

Brendan intends to continue linking the database with the app and adding a forgot password functionality to the app.  Additionally, adding user data tracking and information to their profile will be a major factor in the upcoming sprint.  This will likely deal with several linked systems and must be designed carefully so it can flow smoothly with each component part. 

## Update of the burndown chart

Our burndown chart for Sprint 4 looks quite good. We never were ahead of schedule, but we followed the curve bit-by-bit every couple of days and we were able to finish the issues in a timely manner. Connecting the points of our actual progress does almost give us a nice line, similar to what would be projected. By the end Sprint 4, we were successfully able to finish all of the issues that we originally planned to do. We also were able to finish issues that we added halfway through to the sprint as we found more things that we wanted to accomplish. The long horizontal part from Monday to Thursday can be attributed to us adding more issues and also figuring out how everything is going to work going to online classes as Grand Valley shut down due to COVID-19.

![alt text](https://github.com/jarod-collier/capstone/blob/master/pictures_for_reports/sprint_4_burndown.png "Sprint 4 Burndown Chart")

**Figure 1: Sprint 4 Burndown Chart**

We think that one story point is equal to one hour of work and so we normally try to hit around 90 story points in a sprint as in one week that would be 15 hours of work for each person. For Sprint 5, we are trying to work a whole lot to get the app to be finished and that is why we see that we are trying to accomplish 102 story points this next sprint.

The issues that have been created for Sprint 5 are:
1. Forgot password screen
2. Allow the user to enter their account when they forget their password.
3. Create the expanded cards screen
4. Remove the ability to go back to the sign-in screen
5. Add color and format the app
6. Track the card's ID and allow comments per question
7. Track a user's activity
8. Link the posts anonymous or pastor only settings to the card
9. Add screens for each of the cards icons
10. validate pastor security code before sign-up

## Teamwork Reflections

As with any team, there will always be certain strategies that work well and certain areas that need to improve if we want to be the most efficient and productive team. The strategy that seemed to work well this sprint was to again try to split up each of our tasks so that we do not stomp on someone else’s code. We had no merge conflicts and that is one good sign that we worked well as a team.

Some tactics that did not go well this sprint were lack of communication. We didn’t trample on anyone’s code, but we did find out that we had two solutions to the same problem and then we had to decide which solution worked better for the overall app that we would take. Our team needs to make sure that we get work done on time and by when we say we are going to get it done. 

## Conclusion

The status of the project after Sprint 4 is also quite good. We have finished a large portion of the app and it navigates and acts as a normal app would. All that we have to do is now to add the functionality specific to what we want to do in terms of giving each question a thread. We will likely be able to devote a lot of brainpower to that one task so we are optimistic about the status of the project to continue to be good. 

The status of the group for this sprint was around neutral again. We were quite impressed with what some of the group members were able to accomplish. Unfortunately, we feel that we still are not getting the absolute highest levels of productivity that we could get from everyone. Looking towards Sprint 5, we hope that we all will put in tremendous amounts of time.


