# Welcome to the achievements wiki!
## How to set-up and get the app working on your local system:
1. Clone the achievements repo. 
`git clone https://github.com/NUS-ALSET/achievements.git`
2. cd to 'achievements'.
3. Make sure you have yarn installed on your system. (For Mac: `brew install yarn`)
4. cd achievements/function. Run 
`yarn`
5. cd achievements/. Run yarn start. 
   Runs the app in the development mode.
   Open http://localhost:3000 to view it in the browser.

## Working features:
Login:
![](https://github.com/NUS-ALSET/achievements/blob/master/Images/Screen%20Shot%202018-02-26%20at%204.36.53%20PM.png)

Side drawer:
![](https://github.com/NUS-ALSET/achievements/blob/master/Images/Screen%20Shot%202018-02-26%20at%204.22.39%20PM.png)

There are cohorts like "2018 National Coding Championships - Junior", "2018 National Coding Championships - Senior", "2018 National Coding Championships - Primary" etc. An instructor can enroll their school to a Cohort. This is how to do it:
 





To add a course:

At this point, the project is a starter application with LTI and Google login that users can use to start new LTI Applications. The application can be integrated into Learning Management Systems like Moodle wherein the students/teachers are sent off to the external application (which is lti-starter) and they do not have to log in again. They are logged in using their Moodle credentials. 
Instructors can create new groups just by logging in from an LMS system or logging in from Google and creating new password-protected groups.  LTI users will be able to join these groups automatically by login in via LTI or by logging in with Google, going to the URL for a group, and entering in a password. 

--Features to be implemented--
Users in a group will be able to see the group question and answer it. Owners of the group will be able to see all answers to questions. The answer question GUI simply shows the question and provides a text box to submit an answer.
