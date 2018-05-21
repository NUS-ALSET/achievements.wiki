# Welcome to the achievements wiki!
## How to set-up and get the app working on your local system(for developers):
1. Clone the achievements repo. 
`git clone https://github.com/NUS-ALSET/achievements.git`
2. cd to 'achievements'.
3. Make sure you have yarn installed on your system. (For Mac: `brew install yarn`)
4. cd achievements/function. Run 
`yarn`
5. cd achievements/. Run: `yarn` and then `yarn start`.
Runs the app in the development mode.
Open http://localhost:3000 to view it in the browser.

## For Teachers - Working features:
### 1. Login:
![](https://github.com/NUS-ALSET/achievements/blob/master/Images/Screen%20Shot%202018-02-26%20at%204.36.53%20PM.png)

### 2. Side drawer:
![](https://github.com/NUS-ALSET/achievements/blob/master/Images/Screen%20Shot%202018-02-26%20at%204.22.39%20PM.png)


### Note:
Teachers can get students to enroll in the class and therefore track progress. Or students can solve available public Paths(Topics with material to learn the topic) and learn and practice topics on their own. If students solve assignments for practice on Paths, teacher can only track the progress by assigning the assignment from Path to students in the course.
### 3. Add a new Course to enroll your class:
Head on to the courses tab from the side drawer

On the "Courses" tab:
![](https://github.com/NUS-ALSET/achievements/blob/3fc57a9bb1ca115d3024ff71e967493051a4c87a/Images/Screen%20Shot%202018-04-13%20at%204.58.21%20PM.png)
**Note:** The administration will then make the course public. But even a private course can be shared and accessed using the URL. Just share the URL with anyone you want to give access to.

The administration will also put the course in the right cohort(I will talk about "Cohorts" in a little while). Till the course becomes public, the professor can find his/her course under "My Courses" tab of the "Courses" tab.
![](https://github.com/NUS-ALSET/achievements/blob/3fc57a9bb1ca115d3024ff71e967493051a4c87a/Images/Screen%20Shot%202018-04-13%20at%204.58.37%20PM.png)
Go ahead and "view" the Course and edit it from "Edit" tab inside.
You can Add assignments and edit them from the edit tab.
![](https://github.com/NUS-ALSET/achievements/blob/master/Images/Screen%20Shot%202018-04-13%20at%205.24.41%20PM.png)
![](https://github.com/NUS-ALSET/achievements/blob/master/Images/Screen%20Shot%202018-04-13%20at%205.29.39%20PM.png)
Assignments that the application currently supports:
1. Text - Takes in small text answers.
2. Enter Code Combat Profile.
3. Complete Code Combat level/number of levels.
4. Problems on a Path.

Add Assignments, share the deep link(Link to your course from the URL bar) with your students and they can go right ahead and solve the assignments. 
















A student can also go to the cohorts tab and find his/her school's course set up by the professor, instead of going directly by the deep link(Only if the course has been made public by the admin). To enroll, the student will have to put in the password provided by the professor. 
![](https://github.com/NUS-ALSET/achievements/blob/master/Images/Screen%20Shot%202018-03-06%20at%201.47.02%20AM.png)

Once into the course, the students can then see the assignment problems and solve them. 
![](https://github.com/NUS-ALSET/achievements/blob/master/Images/Screen%20Shot%202018-03-06%20at%201.49.48%20AM.png)

The professor can choose to make answers of students visible to the rest of the students. Here is what a professor sees when inside his/her course. Notice how it is unlike the screenshot above, which students of course see, the "Edit" tab and the "Instructor View" tab are missing from the students' view.
![](https://github.com/NUS-ALSET/achievements/blob/master/Images/Screen%20Shot%202018-03-19%20at%204.00.21%20PM.png)

In the "Instructor's view" tab, the instructor can see the answers to the text-questions for all students and completion status for other question types. 
![](https://github.com/NUS-ALSET/achievements/blob/master/Images/Screen%20Shot%202018-03-19%20at%204.00.05%20PM.png)

### 4. Cohorts:
Cohorts is a way of grouping courses together. Currently, the cohorts are ranked by number of participants in each course. Example cohorts are classes put into 2 cohorts- Junior schools in Singapore and Senior schools in Singapore. Ranked by the number of participants. So Junior schools are ranked against each opther and senior schools are ranked against each other, which is a fair seggregatiion.
![](https://github.com/NUS-ALSET/achievements/blob/master/Images/Screen%20Shot%202018-03-06%20at%201.47.02%20AM.png)

![](https://github.com/NUS-ALSET/achievements/blob/master/Images/Screen%20Shot%202018-04-26%20at%204.39.50%20PM.png)

## 5. Paths:
Paths are a way to let students do self-paced learning of any topics available in Paths. Admin adds Paths. Private Paths can be added by anyone and admin can choose to make them public so that anyone can access them.
Paths and courses are different in the sense that Paths are available for self-paced learning. Whereas, in courses, teachers make assignments, set deadlines and choose whom to give access to.
The kind of Problems that can be assigned on a path are:
1. Text
2. Jupyter Notebook
3. YouTube
4. Game - In development, will be released soon.  

## 6. Integration with Learning Management Systems(LMS)-Moodle:
The project application supports LTI and Google login. The application can be integrated into Learning Management Systems like Moodle wherein the students/teachers are sent off to the external application (which is Achievements) and they do not have to log in again. They are logged in using their Moodle credentials. Follow the instructions below to setup Achievements as an external tool into your moodle cloud website (Ensure you have a moodle cloud website. If not, go ahead and signup for free [here](https://moodlecloud.com/)).
1. Add a new course if you do not have one.
2. Go inside the course, and open settings drop-down from top right corner. Select "Turn editing on" from the drop down.
3. Click on "Add an activity or resource" 
4. Select "External tool" next.
5. Configure the tool with the following details:
   1. Tool URL: https://us-central1-lti-achievements.cloudfunctions.net/ltiLogin
   2. consumer key: "AWESOME_CONSUMER_KEY"
   3. secret: Mail admin at [ALSET](http://nus.edu.sg/alset/) to request for the secret.
6. Save and Display the course.