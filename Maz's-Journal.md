### 1/10/2020 (1 hour)
Started my development journal, read the capstone info doc.

### 1/11/2020 (2 hours)
Group meeting to decide what the project features should include and work on the prospectus.

### 1/14/2020 (1 hours)
Completed the 3 parts on the Git Tutorial.

### 1/15/2020 (2.5 hours)
Watched the Git Tutorial, had a meeting with the team discussing what tools to use.

### 1/22/2020 (3 hours)
Started creating the low fidelity prototype, 7 screens created.

### 1/23/2020 (1 hour)
Created 3 more screens for the low fidelity prototype.

### 1/25/2020 (2 hours)
Finished the last screen for the prototype. Created the storyboard. Added them to the feasibility report doc.

### 1/26/2020 (4 hours)
Finished the storyboard, the system organization, and development parts of the feasibility report.

### 1/29/2020 (1.5 hours)
Re-initialized the react-native project from the git repo, tested that it works. My laptop took longer than expected running the emulator. 

### 2/2/2020 (8 hours)
Installed VSCode. I installed react-native, started a tutorial project but ran into simulation issues, kept working on solving them.

### 2/3/2020 (7 hours)
Finished a basic login screen to test the functionality of the database, started UserType Screen. 

### 2/4/2020 (4 hours)
Finished UserType Screen, PastorsSecurityCode Screen, UserSignUp Screen, PastorSignUp Screen. 

### 2/9/2020 (2 hours)
Wrote my part of the sprint 1 report. Added issues for sprint 2. 

### 2/13/2020 (4 hours)
Team meeting, rebuilding the project to fix navigation issues. Setup the project on the iMac for faster development.

### 2/15/2020 (6 hours)
Downloaded android studio to run both environments. I had issues compiling on both the iMac for iOS and laptop for android. iOS fixed. Created a basic new post screen.

### 2/16/2020 (5 hours)
Worked on fixing the android issues (not yet fixed) and finishing the basic new post screen (had issues with the checkboxes). created a pull request for the new screen.

### 2/18/2020 (2 hours)
Android emulator finally works. Started working on issue #23.

### 2/19/2020 (3 hours)
Group meeting reviewed pull requests and merged. Imported FireBase to the project. Worked with Jarod on the android vs. ios buttons issue.

### 2/22/2020 (5 hours)
Fixed keyboard covering text input. Worked on figuring out the issue with the checkbox icons. Icons show but are not updating on Press.

### 2/23/2020 (8 hours)
Linked Firebase Database to the App. Made sure everything runs together. Fixed the re-rendering issue for the checkboxes. Edited the presentation slide, and added sprint 3 issues to ZenHub.

### 3/3/2020 (1.5 hours)
Made the post screen send the questions to the DB to start testing the main feed page.

### 3/4/2020 (6 hours)
Created the Main feed screen and it reads data from the DB and puts them in cards.

### 3/6/2020 (4 hours)
Tried to fix the icons issue. FontAwesome breaks the checkboxes.

### 3/7/2020 (7 hours)
Icons added to cards. Main Feed Screen done. Working on the loading screen to allow the retrieval of the data from the DB before rendering the main feed screen (having issues with re-rending).

### 3/8/2020 (0.5 hour)
prepared mainFeedScreen branch to be merged with the development branch. Wrote my sections of the sprint report.

### 3/9/2020 (5 hours)
Issues accord after merging with the mainFeedScreen. Tried to fix them. (the screen will wait for the data from the DB but the screen wont render now). 

### 3/13/2020 (3 hours)
pulled new updates and had to deal with merging issues. Fixed the loading issue. Added the logo to the app.

### 3/14/2020 (3 hours)
Added refresh feature to the main feed screen and cleaned up the code.

### 3/19/2020 (7 hours)
Stored user info from the sign-up screen. Generated a random security code for every pastor on signs up. Events screen renders an "Add event" button" only if the user is a pastor.

### 3/20/2020 (6 hours)
Finished the add event screen and got the events screen to render cards with the events in the DB.

### 3/21/2020 (4 hours)
Created a basic user profile screen. The screen will look different for a normal user and a pastor user. Needs to be connected to the DB now.

### 3/22/2020 (2 hours)
Connected the profile screen to the DB. The screen looks different for different user types. Wrote my sections of the sprint 4 report.

### 3/26/2020 (1 hour)
created a function to validate pastor security code when a new pastor tries to sign up.

### 3/27/2020 (7 hours)
Error checked the pastor's security code validation. Added the thread screen, users can comment on posts (comments don't render yet).

### 3/28/2020 (2 hours)
Finished the thread screen and added the comments as cards.

### 3/29/2020 (3 hours)
implemented the anonymous and pastor only functionality in the threads and posts. Fixed the repeated loading issue on the events screen.

### 3/31/2020 (6 hours)
implemented a function to validate usernames upon sign-up so each user will have a unique username. fixed the issue of users cannot comment on their own posts if the pastor-only option was selected on a new post. Added delete account and sign out functionality to the profile screen.

### 4/1/2020 (1 hour)
Added the logo as a header instead of the text 'Main'.

### 4/4/2020 (2 hour)
Fixed header colors, style, and profile screen test alignment. Waiting on other issues to be pushed to do the finishing touches.

### 4/5/2020 (4 hour)
Fixed merging issues. Updated profile screen to fetch user post and comment numbers.

### 4/9/2020 (6 hour)
Fixed About me in profile screen. Added like functionality.

### 4/11/2020 (8 hour)
Added report functionality. Added reset password from profile screen. Started adding "Add event to calendar".

### 4/17/2020 (10 hour)
Refactored all the screens to work with classes. Got rid of unused/commented code. Fixed code styling issues.

### 4/19/2020 (8 hour)
Created comment report function, cleared text input fields on login and new post screens. Changed app name after minor issues.

### 4/20/2020 (4 hour)
Cleaned up node modules. Helped Jarod fix android new event pop up closing issue. Peer evaluations.

# Total: 183 hours