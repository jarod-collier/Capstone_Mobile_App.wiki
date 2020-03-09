# Sprint 3 Report

**Prepared by: Jarod Collier, Mazen Ashgar, and Brendan Cronan**

## Introduction

Our group, Team St. Johns, has been continually developing an app to help bring those in the religious community together. We have spoken with Pastor Marin and others from St. Johns and they like the direction that we are going. Our solution is to create a cross-platform app that will act in a similar fashion as Instagram where there are four main tabs at the bottom that allow the user to navigate to different areas within the app. Each of us will have our hands in all of the pages, but as far as our interests go, Mazen will be working on the main scrolling page and getting it to connect with the database, Jarod will be working on making sure the nested navigation works within the app, while Brendan will be working on creating a random security code for pastors.

In this report, we describe the intended progress, progress reflection, and problems encountered in Sprint 3 and the projected progress for Sprint 4.

## Intended Progress

Jarod’s intentions for Sprint 3 were to get the navigation bar for the app working and create prototype placeholders for all of the other pages. In order to make the navigation bar useful, the app has to be able to seamlessly switch from tab to tab while also showing the user what tab they are on. Jarod wanted to research to see what react-native has to offer as he imagined that many other apps have done something similar in terms of nested navigation. 

As for Mazen, the plan for Sprint 3 was to get the main feed screen finished, generate fake posts to test the main feed screen, and get the logo designed by our graphic designer. The fake posts needed to be generated first to make sure the main feed screen can retrieve the data from the database and put them into cards, then display them. A sketch of a possible logo needed to be sent to the graphic designer.

Brendan intended to get the main getting/setting functionality completed for this sprint so that we could get user setup fully functioning.  Additionally, he intended to complete the pastor’s security code generation and storage functionality.  

## Progress Reflection

To date, Jarod was able to get the bottom navigation bar working and create placeholders for the other pages. The bottom navigation bar has 4 tabs and each has its own icon. The icons can each be colored differently and the tint of the icons will change based on which of the screens is currently in focus for the user. Nested navigation is needed as Jarod does not want the bottom navigation bar to be there when the user is logging in or signing up. The first couple of pages need to be replaced by the previous page whenever the user clicks a button rather than giving the user the freedom to move back and forth. This functionality is not there in its entirety right now, but some nested navigation is there to still allow for the app to be used. 

Mazen has created all the fake data needed using the new post screen which stores the data in the database. The main feed screen has been fully developed and is able to retrieve data from the database and place them in an array of cards to be displayed on the screen. The cards are fully developed with the icons and text that need to be there as they were shown in the prototype. The logo was developed with the graphic designer and received. It will be added to the app next sprint. 

Brendan was unfortunately unable to complete in full any of the things he set out to do for this sprint but made good progress on both issues as well as learned a few things. Progress includes researching and writing the getting/setting from the database but unfortunately, it is not fully functional.  Additional progress includes nearly all of the security code generation and authentication logic.


### Problems Encountered

Jarod had quite the issues trying to get the icons to show up in the navigation bar. Getting the navigation bar itself also proved to be a pain as there is a lot of example react-native code that simply did not work, but it was nothing compared to the attempts of trying to get the icons to work. The library that Jarod eventually went with is called react-native-vector-icons. It also happened to have a lot of outdated examples on the internet and it took combining a couple of snippets of code to work. Once Jarod got the icons to work with the bottom navigation bar, he found that there has to be the nested navigation. This also proved to be quite the hurdle as the App.js file now needs to be substantially more complex to allow for the app to navigate differently depending on the screen the user is on.

Mazen had a lot of issues with the icons as well. Different online examples were attempted and they all failed. The icons were not recognized by the app and kept crashing it. Eventually, a previous method was used, from the checkboxes in sprint 2, and it fixed the issues. Another problem that Mazen had was that at the first render of the main feed screen it wouldn’t show any data, which was identified as the data wasn’t being pulled fast enough to show as the screen rendered. Several attempts to fix the issue were made, however, because we are not creating our screens as classes, it was hard to get the screen to re-render after the data had been fetched from the database. Mazen tried to add a loading screen until the data had been fetched, which worked when the data wasn’t fully ready yet, but the variable that tells the screen that the data is ready was hard to change state which would cause the screen to re-render. 

Along with several difficult bugs and hangups, the loss of a week for this sprint was a primary contributor to Brendan’s lack of measurable progress.  With the setbacks and lack of time, it was difficult to close out the issues for this sprint.  In addition, there were several issues with pulling data from firebase where it would get lost along the pipeline somewhere and diagnosing that issue was time consuming. 

## Projected Progress

In terms of what Jarod is looking to do in the next sprint, he wants to focus largely on the navigation between pages and making those other pages have their complete functionality. He will at least have 3 layers of nested navigation to make everything work smoothly. The login page will need to be a layer, the four main screens will each have their overarching layer of bottom navigation, and then there will need to be different layers of navigation based on the screen that the user is on. Jarod also plans to make the events and user-profile pages have complete functionality. 

Mazen will work on adding the logo to the app, fixing the loading issue in the main feed screen, and creating the user profile screen. The main focus now is to get the loading issue fixed. A possible solution is to convert all the screens to classes, however, that might create issues with the navigation. The logo addition should be fairly easy. As for the user profile screen, it needs the storing of the signup information to be done before Mazen can pull that data from the database and display it on the screen. 

Brendan is optimistic that the two tickets that had to be moved to the next sprint will be resolved in the first part of the next.  In addition, Brendan wishes to finalize a lot of the user information storage/retrieval for both regular, anonymous and pastor users.  In the next sprint, with more time and research from the past sprint, Brendan is hoping that the leftover tickets will be easily resolved and that he can move on to sprint 4 issues.

## Update of the burndown chart

Our burndown chart this sprint looks rather bad as midterms week before spring break stressed all of us out. Then when we started working on the issues during spring break, they turned out to be quite difficult and we were not able to finish them and move them to the “closed” section until later in the week. We did not finish all of the story points that we wanted to this sprint as we had two issues that our team could not get to. Our burndown chart can be seen in Figure 1.

![alt text](https://github.com/jarod-collier/capstone/blob/master/pictures_for_reports/sprint_3_burndown.png "Sprint 3 Burndown Chart")

**Figure 1: Sprint 3 Burndown Chart**

Concerning changes that need to be made to the Burndown Chart, we can see that the two issues that did not get completed in Sprint 3 will be moved into Sprint 4. Particularly, the issues “Generate security code for pastors” and “Store info from sign up to DB” will be moved into our Sprint 4. We think that one story point is equal to one hour of work and so we normally try to hit around 90 story points in a sprint as in one week that would be 15 hours of work for each person. For Sprint 4, we are keeping the total number of story points initially low at 70 so that we make sure that we can get everything done first. If we finish everything we wanted to do, then we will add more issues.

The issues that have been created for Sprint 4 are:
1. Get bottomTabBar and Screen navigation to work together
2. Create pastor profile screen
3. Create user profile screen
4. Create basic events screen
5. Add logo to app
6. Store info from sign up to DB
7. Generate security code for pastors
8. Main feed needs to wait for DB before rendering

## Teamwork Reflections

As with any team, there will always be certain strategies that work well and certain areas that need to improve if we want to be the most efficient and productive team. One strategy that seems to be working well is how we have divided up the work. The worst thing to do when coding is to stomp all over other people’s code. We have made it so that our team can each work on different parts of the project at once so we can be as productive as possible.

Tactics that did not work well and thus, issues that we need to improve on are well-rounded motivation. Since it was midterm week and then spring break, our team found it hard to get into work mode for this project. Once we did get into work mode, we were able to finish most of the issues that were assigned to each of us. Unfortunately, we still need to work on communication as a way to solve a problem was already figured out, but everyone was not aware.

## Conclusion

The status of the project so far is definitely a good one. The app can do a lot of the basic functionality that we want it to do and we need to just add in the complexity. That is a nice weight off of our team’s shoulders as getting everything set up is often the hardest part. We think we will be able to power through the rest of the code.

The status of the group for this sprint was neutral to bad. We did not work nearly as much as a team as we should. We all need to be aware of what everyone is doing and how much work everyone else is putting it to make sure it is fair. We do not want any singular person to have to carry the rest through the project. We mainly want it to be a good experience for everyone. 


