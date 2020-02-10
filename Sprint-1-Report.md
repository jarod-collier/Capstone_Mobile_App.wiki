# Sprint 1 Report

**Prepared by: Jarod Collier, Mazen Ashgar, and Brendan Cronan**

## Introduction

Our group, Team St. Johns, has been continually developing an app to help bring those in the religious community together. We have spoken with Pastor Marin and others from St. Johns and they like the direction that we are going. Our solution is to create a cross-platform app that will act in a similar fashion as Instagram where there are four main tabs at the bottom that allow the user to navigate to different areas within the app. Each of us will have our hands in all of the pages, but as far as our interests go, Mazen will be working on the main scrolling page and the events page, Jarod will be working on the subsection of a given thread and the posting of a thread pages, while Brendan will be working on the profile page.

In this report, we describe the intended progress, progress reflection, and problems encountered in Sprint 1 and the projected progress for Sprint 2.

## Intended Progress

Jarod’s intentions for Sprint 1 were largely to address the two issues of “Figuring out cross-platform code deployment to iOS and Android” and “Research React Native”. He wanted to make sure that the entire team was on the same page as we went forward developing the app. Jarod, whether it is at Gentex or school projects, has seen many groups be “productive” and get a lot of work done to eventually find that some people were not on the same page and some people’s work has to be scrapped. That is one of the worst feelings and so Jarod’s goal was to make sure we all had a good direction to head. He also wanted to sit down with Dr. Engelsma and Pastor Marin to make sure all sides are happy with the proposed outcome of the project. Once all of that initial research was done, he wanted to help Mazen get the basic front-end working on the Android side. 

As for Mazen, He intended to start creating the basic front-end screen. By creating the basic screens, mazen wanted to make sure that user input can be taken to test the database functionality. The screens do not need to be complete, however, the basic structure of how it should look and function was the intended plan.

Brendan's main focus for this sprint was to get the development environment set up properly as well as to create and initialize a Firebase database.  He intended to perform the preliminary linkages between the database and the app and design the database structure used for the project.  

## Progress Reflection

To date, Jarod is rather pleased with the progress of the team to date. He feels that our team has a solid sense of direction and that we know how we want to move forward. It now just becomes a question of whether we will be able to continue moving forward and Jarod strongly believes we will see everything to completion. Things are going well in planning and prototype aspects of our project as we have been able to turn the low-fidelity prototypes into actual screens that we can manipulate on our devices. We also have been able to consistently meet up with the pastor and IT people from St. Johns and we feel that we have a lot of support. As we have been developing the app, one of the biggest lessons we have learned is to test to make sure that the code works on both platforms. After Mazen made the screens, Jarod pulled them down and wanted to run them on his Android emulator and he found that a couple of them had some interesting errors. We want to be sure that the code works cross-platform above all else. 

Mazen is feeling confident that the project is on track after 5 out of the 11 basic screens have been developed. The screens are basic as in it has the text input boxes that are needed and the inputs can be saved to variables to interact with the database. More testing could have been done to test the functionality of the database with the variables to confirm that it is sufficient. As a team, the progress of development has been appropriate with the fact that some team members are having issues with react-native and the emulators. 

Brendan is confident in the database design concept and thinks that it will be a good start that can be built upon and refined as needed.  Additionally, the initialization of the Firebase DB was successful.  However, there were some roadblocks that led to certain goals not being met to his desired level.

## Problems Encountered

Jarod has noticed there have been a few problems technically and as far as group management goes. The most significant technical problem has been figuring out why there would be errors on the Android side of things but not the iOS version. We know that React Native has a module called “Platform” where we can set specific pieces of code to be run based on the operating system of the phone, but the issue then becomes trying to figure out what part of the code is failing and where we should split it up. In terms of group management, now that we know how we want to start developing code, we have figured out that Mazen will manage the iOS side and Jarod will manage the Android side of the user interface, while Brendan will be tasked with managing the online database. There have been some changes made to the estimation of issues as we figured we would be able to get a lot more work done than what we actually were able to accomplish. We will make sure that when we estimate the issues for the next sprint, we will attempt to be more aware of what can be done in two weeks. 

Mazen had issues when trying to connect the screens, to have a button switch screens for the user. The official documentation says to install specific libraries, however, issues were encountered when trying to compile after trying to use StackContainers. Moreover, Mazen was able to display all the screens that were developed on an iOS emulator, but when Jarod ran the same code on the Android emulator he ran into issues displaying certain screen which was weird, because the screens that had issues didn’t have any components that are different than the screens that were successfully displayed. Also, the team has been able to get a graphic designer to create the logo for the app, but haven’t been able to find someone to style the backgrounds and design of the app. As for group management, unfortunately full group meetings were hard to plan due to some members being busy. Yet, discord meetings were easier to do. 

Brendan encountered a lot of problems loading the application on both IOS and Android that caused a large time sink.  Additionally, after initializing the Firebase DB, he had several difficulties linking that process with the app but is optimistic after a lot of unplanned research that early in the next sprint it should be remedied.  

## Projected Progress

In terms of what Jarod is concerned with for the backlog of Sprint 2, there will not be any changes. For the team as a whole, there will be two issues that are coming forward from Sprint 1 to Sprint 2 and those deal with setting up Firebase on its own end and then getting that structure to work properly with the app. The biggest issue that Jarod wants to accomplish for the next sprint is to be able to link all of the pages together so that when the user clicks on any of the icons at the bottom they will be taken to the correct screen. As far as referring to the velocity report goes, we were able to complete 36 of the 56 story points that we had planned for this sprint. 

Mazen believes that Sprint 2 should be more detailed and divide the general issues into multiple specific ones. He will make sure to break the issues he will be working on to more manageable smaller and definitive issues. That will make the velocity chart look better and more accurate. The current Sprint 2 issues will get two more issues from Sprint 1 which are concerned with the Firebase. 

In the next sprint, Brendan aims to iron out the oddities of the Firebase DB connections and to finalize the DB design with the group so that we can design our application intelligently around this.  Similarly to his teammates, Brendan also aims to be much more specific and intentional about ZenHub management so that they can accurately assess the group's progress.  

## Update of burndown chart

Our burndown chart, unfortunately, looks like the classic example of a group forgetting to update their issues until the very last day. We had been researching over the course of the sprint and it wasn’t until we read the example Sprint 1 report that we found out that we should make each individual research item its own issue so it can be tracked better. Issues such as “Research more about React Native” is too broad and so we can not close that until the end of the sprint anyways. So our burndown chart will look rather lame, but it is shown in Figure 1. 

![alt text](https://github.com/jarod-collier/capstone/blob/master/pictures_for_reports/sprint_1_burndown.png "Sprint 1 Burndown Chart")

**Figure 1: Sprint 1 Burndown Chart**

Concerning changes that need to be made to the Burndown Chart, we can see that the two issues that did not get completed in Sprint 1 will be moved into Sprint 2. Particularly, the issues “Basic initialization of Firebase” and “Establish the main structure of Firebase Database” will likely be renamed and reconfigured to fit into our Sprint 2 plan. We are renaming them, respectively, to “Create the Firebase Database on Google's server to allow us to store data there” and “Link the Firebase Database with our app and figure out how to send information.”

The issues that have been created for Sprint 2 are:
1. Find out why Android emulator is erroring when displaying currently developed screens
2. Fix Android emulator is erroring when displaying currently developed screens
3. Research how to link screens
4. create main feed screen
5. Link screens in a stack

## Teamwork Reflections

As with any team, there will always be certain strategies that work well and certain areas that need to improve if we want to be the most efficient and productive team. One strategy that seems to be working well is when we will talk together and go back-and-forth on ideas to come up with the best strategy to move forward. Another strategy we found that we liked is the classic “divide and conquer” mentally where we each do something entirely different and come back together at the end and see if it all meshes together. 

Tactics that did not work well and thus, issues that we need to improve on are well-rounded motivation. Mazen did a lot of work creating the initial 5 pages and getting the project going and we have to make sure that we do not get stuck in this “research” loop where we constantly try to research ideas rather than just start coding and actually make progress. If we can strive to work two hours a day for five days rather than one 10-hour day, then we should be in a much better state.

## Conclusion

The status of the project is somewhere in the range of decent to pretty solid. There seems to be substantially less stress as we have a start and now how we want to move forward, but that also means we have a lot we have to accomplish in a few short months. We know it can be done, we just will have to put in a lot of work to make it happen. We are ready for that challenge and welcome it entirely.

The status of the group is again, decent. We have to make sure we all keep up our motivation and continue to work daily on the project so that we do not get stressed when the semester comes to an end. 


