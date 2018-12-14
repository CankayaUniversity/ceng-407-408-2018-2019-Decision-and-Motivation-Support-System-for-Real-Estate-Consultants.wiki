# 1.INTRODUCTION
## 1.1 Purpose
The purpose of this Software Design Document is to provide details of the project “Decision and Motivation System for Real Estate Consultant Based on Data Analytics”. 
The target audience is real estate consultants. Our project will help real estate consultants in decision making and keeping their motivation up. The real estate consultants will require a decision support to whether accept or decline the portfolio. Also, newcomers to the field will require decision support in order to have an idea about the worth of the portfolio. Moreover, motivation is the essential key for sales department in all companies. Therefore, to be able to sell a portfolio, the consultant should be motivated. 
The goal of the project is to offer decision support and help real estate consultants to keep their motivation up in which will help with their portfolio sales. 
For a consultant, in order to profit from a portfolio, the consultant should have detailed information about the portfolio. Our project, steps in this stage to help the consultant about whether to accept the portfolio or not after the consult# ant give the information about the portfolio to the system. The system will return the approximate value of the portfolio and the approximate time that the portfolio may take to be sold. Moreover, the consultant must be motivated in order to convince the customer to buy the portfolio. Therefore, if the consultant is not feeling motivated, the consultant can use the application to get motivated. The consultant will set goals  for daily and weekly basis. If a goal is completed, the consultant will earn points. At the end of the week, according to the rankings between all the consultants, badges will be given to the consultants. 
## 1.2 Scope
This document is the design description of the project “Decision and Motivation System for Real Estate Consultant Based on Data Analytics”. To develop our application we will use Android Studio. In the application there will be tabs for different purposes. The application will aim to help on decision making and motivation support.
In real estate to sell a portfolio, the consultants need to convince the customer that the portfolio is what they have been searching for. Every consultant have unique way of selling a portfolio. However, in this process there is one essential thing, which is required, is keeping the motivation up. Moreover, some real estate consultants may need decision support in order to have more detailed idea about the portfolio’s value. The goal of the project is to help real estate consultants with keeping their motivation up and offering them decision support. Achieving something increases the motivation of a human being. Therefore, in our project, we aim to motivate the real estate consultants by giving them badges according to their weekly rankings of goals completed. Moreover, real estate consultants are working in their specialized fields. However, when they get a portfolio out of their specialized fields, they require decision support to have an idea about the value of the portfolio. Therefore, we also aim to help consultants by offering them decision support for accepting/rejecting a portfolio.
For the development, we have chosen Android Studio. Android Studio is a application development platform for Android devices. For the coding of the project, Java language is used in Android Studio. 
## 1.3 Glossary
![Glossary](https://github.com/CankayaUniversity/ceng-407-408-Decision-and-Motivation-Support-System-for-Real-Estate-Consultants/blob/master/sdd_figures/Glossary.png)

## 1.4 Overview of Document
The SDD is divided into subsections. Chapters and brief content of the chapters are explained below.
Chapter 2 is the Architectural Design of System section in which the general architecture of the system is explained by the class diagrams, activity diagrams and the design elements of the system.
Chapter 3 shows the Database Diagram. The section will include tables and the relations between them.
Chapter 4 contains Graphical User Interface Design in which the design of the system is explained. 
Chapter 5 is the section where the references that are used in the paper is stated.
## 1.5 Motivation
We are computer engineering students who are willing to learn new technologies and helping people. After our interview with real estate consultants, we saw that, consultants need support in order to keep themselves motivated whereas the newcomers to the field or consultants who are working away from specialized fields require decision support to have backed up estimation of the portfolio. Therefore, we researched about strategies to motivate a person. We found out that in order to motivate a human being, easiest way is to make them feel like they achieved something. Therefore we included badge system in our application. Also, for decision support, we obtained data of previous sales in Ankara with all the information of the sales such as; value, location, size and many more. We used this data in order to offer decision support to consultants. Our aim is to help consultants while they are selling a portfolio. 

# 2. ARCHITECTURE DESIGN

## 2.1  System Design Approach

During the process of this project we decided to use scrum which is a framework within which people can address complex adaptive problems, while productively and creatively delivering products of the highest possible value[1]. To use this framework efficiently, we decided to split the development process into sprints which consists of the specific tasks. The sprint durations are in dynamic length because it is not desired to waste time on a task longer than needed. As predicted, they will last 30 days on average. When a sprint begins, the team starts to take all the responsibility and gathers up to discuss the current progress, brainstorm the solutions. When finishing the sprint, the team presents the part of product completed to evaluate criteria in overall. Because we are developing a mobile-based system which mainly helps the real estate consultants, we always interact with the consultants. Thus, the requirements always change. It is easier to overcome the changing requirements of the customers with this development process. Because agile methodology is more communication-oriented, we have a chance to gather knowledge about the field we have lack of experience. So, in the light of these facts, scrum/agile is suitable for our project.

![GanttChart](https://github.com/CankayaUniversity/ceng-407-408-Decision-and-Motivation-Support-System-for-Real-Estate-Consultants/blob/master/sdd_figures/GanttChart.png)

_Figure 1 Gantt Chart_

The tasks in the Gantt chart (Figure 1) as follows;
In the Documentation Process, firstly literature research will be done. In this process, topics and projects about our project will be investigated. The topics to investigate are: mobile apps and decision support, challenges for consultants, data mining in real estate, motivation and gamification. Moreover, meetings with REMAX-Lot employee will be arranged to analyse the needs and the functions of the project.

During Sprint 1, the functions that are determined for senior consultants will be designed and implemented to the system. All of the pages will be improved and designed. Also, the testing of the improvements will be done. At the end of the sprint, we will be having an app that will perform junior consultant mode.
During Sprint 2, we will be working on Manager mode. This mode is created to manage the registered consultants. We will be designing and implementing Manager mode in this sprint. While doing so, we will be using Android Studio. Therefore, we will be having an android app to perform management mode.
During Sprint 3, we will be working on design and implementation of senior consultant. At the end of the spring we will be testing all the stages and have improvements accordingly. We will be having a program that will perform all consultant modes at the end of this package. 
Lastly, we will be testing the code we wrote. Unit tests and improvements of errors will be done. During the delivery stage of the project, the project will be delivered to the REMAX-Lot after supervisor’s evaluation. 
### 2.1.1 Class Diagram
![ClassDiagram](https://github.com/CankayaUniversity/ceng-407-408-Decision-and-Motivation-Support-System-for-Real-Estate-Consultants/blob/master/sdd_figures/ClassDiagram.png)

_ Figure 2 Class Diagram of DMSS_

Figure 2 describes the structure of system by showing system’s classes and relations between them. The main class of DMSS is User which defines attributes of a user in general. Manager and Consultant classes are specific types of user which are inherited from User class. Manager and Consultant have all the attributes that User has but they have also specific attributes and functions. For example Manager has a function called matchBuddies which enables Manager to select the Junior and Senior Consultant couple to be matched.  In a similar way Junior Consultants and Senior Consultants are subclasses of Consultant class. They have updateEvent, setGoal, usePortfolioAnalysis in common as an example. But Senior Consultant can use assignTask function to assign a specific task to his/her buddy.The Match class shows the matched buddies that manager matched and keeps the identifiers of both Senior and Junior Consultants. In addition to that it has a duration time. The Task class is a representation of tasks in the system. They can be created by a Consultant herself/himself or can be assigned by Senior Consultant. If it is assigned then it will have assignerID which is a ID of a Senior Consultant. The attribute isDone shows the status of task. The Badge class has badgeID which is unique and the other attributes name, photoURL to identify badges in the system. The classes Tasks and Badge have a composition relationship with the class Consultants. Although the Admin class seems as type of user, it is not a user of system. Admin is user of web module of DMSS project so it is not a specific type of user. We defined Admin as different from other user types. The AnalysisResult class will keeps the results of data analysis which is done with different algorithms in different times. Keeping analysis results will provide trackable analysis to observe improvements of model.
## 2.2 Architecture Design of System
![Modularization](https://github.com/CankayaUniversity/ceng-407-408-Decision-and-Motivation-Support-System-for-Real-Estate-Consultants/blob/master/sdd_figures/Modularization.png)

_Figure 3 Modularization of System_

According to the structured modularity in Figure X, the system consists of web part for the admin mode, mobile part for manager and consultant mode module. Each one of them has their own functionality as seen. Because our project contains a part of a new technology, data mining, the admin mode has a function related to it. The admin can see the results of the models created for portfolio analysis and compare the results of them to choose which one will be next for upcoming records. When a new record comes, the admin also can update the model.  In manager mode, the user can see the rankings and match “buddies”. Meanwhile, we decided to gather all the mutual functions of senior and junior consultant in one mode “Consultant”. The functions include show rankings, add/update events, set goal etc. In addition to that, senior consultant can assign task to his/her buddy.

### 2.2.1 User Management

This system is available for many type of users including manager, consultant and admin. While the operations of the manager and the consultant are handled at mobile platform, the operations that concerns admin are handled in the web part. The details are given in the following sections.

### 2.2.2 Mobile Application

When manager or consultant clicks the application icon, s/he is welcomed at the sign in page. If the user is not registered before, s/he must click the “Haven’t signed up yet?” button to create an account. After clicking that button, s/he must provide the credentials. Then, the system will send an activation code to his/her email to successful register. Other than that if the user forgets his/her password the system allows to set a new one. If none of these situations occur which means user successfully logins the system, s/he will be redirected to the page according to his/her authorization rights.  

**2.2.2.1 Junior Consultant Mode**

Generally speaking, after the application activates the Consultant mode, one the functions that the consultant can do is setting a new goal after providing additional information. The other one is adding/updating an event. Not only the real estate consultant meets with the customers, s/he also searches for an house to sell. So, the plans may change in any time and the user must be able to change his/her plans accordingly. The other important functionality that the system provides for consultants is allowing them to use the portfolio analysis. That is, when the properties of the house is provided by the consultant, the system will estimate a result that is related to the price of the house and how long it will take to sell that house. So that, the consultant can inference whether s/he must buy that portfolio or not. Besides that, the consultant edit his/her profile and change the preferences.

**2.2.2.2 Senior Consultant Mode**

When the application activates the Senior Consultant mode, Senior Consultant can do everything that the Consultant does but in addition to that, s/he can assign task to his/her buddy after providing the details such as title of the assignment and the deadline. 

**2.2.2.3 Manager Mode**

When a freshman comes, s/he must be assisted by an experienced person. So, when the application activates the Manager mode, the manager can match the freshman also known as Junior Consultant with a Senior Consultant by selecting from the system.  

### 2.2.3 Web Application

By using the web applications, the admin can now develop and operate simpler, and achieve his/her objectives much faster without idling around. 
 
**2.2.3.1 Admin Mode**

Since the data mining part of the system is being done with a different kinds of models, when the admin logins to the system, s/he can keep track of the results of these models and choose the next one based on their accuracies. S/he can also insert new row(s) to the model and update it.
### 2.2.4 Activity Diagram
![ActivityDiagram](https://github.com/CankayaUniversity/ceng-407-408-Decision-and-Motivation-Support-System-for-Real-Estate-Consultants/blob/master/sdd_figures/ActivityDiagram.png)

_Figure 4 Activity Diagram of DMSS_

Figure 4  shows how the system works as an activity diagram. First of all, the users are all predefined in the database as the senior/junior consultant or the manager. All users are welcomed in the login page when they click the application. After the successful login, the user is redirected to the main page that they are assigned to. For the sake of simplicity, only one of the most important functions of each user is shown in the diagram. For example, the manager can match the consultants as buddies. S/he can click the function and select the appropriate people to form the couple “buddies” before saving. The senior consultant can assign tasks to his/her buddy. S/he can click the icon for this function and give the details of the assignment. Meanwhile the junior consultant can set a goal himself/herself after giving the details of the goal. 


# 3. DATABASE DIAGRAM
![DatabaseDiagram](https://github.com/CankayaUniversity/ceng-407-408-Decision-and-Motivation-Support-System-for-Real-Estate-Consultants/blob/master/sdd_figures/DatabaseDiagram.png)

_Figure 5  Database Diagram of DMSS_

This figure is a representation of database design of DMSS. It is consists of tables that stores information in a structured way and relations between tables. DMSS system has 3 different type of user and the main focus of system is User. All the other tables are associated with User table from different perspective. The User table keeps information that defines users with their attributes such as name,surname, email etc. The userID is a unique key that is assigned to user by the system in the registration step. The table UserType keeps user types which is shown in the User table as foreign key. Table Task keeps all tasks that are created by consultant or assigned to junior consultant by a senior one. If the task is created by him/her assignerID and ownerID will be the same. Like UserType the TaskType table keeps types that a task can have. Table Match will store each match, the unique ID’s of buddies. The table Badge is a storage of badge data that consists of image and name of badge. Lastly, the GainedBadge table will keeps records of badges that a user gain.

# 4. GRAPHICAL USER INTERFACE DESIGN

Designing an interface is a tough part of a system. It is important to design an interface which operates every function without conflict as well as is pleasing to the eye. When we designed this interface for the real estate consultants, we considered many qualifications. We tried to clarify everything by adding a descriptions and explanations enough but also tried to keep it concise in order for real estate to spend too much time on reading so much text. Also, we tried to implement all the functions in consistent way such that different buttons, tabs, icons and other interface elements are introduced for real estate consultants to recognize them as they stand for different context. While we were doing that, we considered the maintainability and did everything in the template form so that when we arrange the whole system with upcoming requirements, it could be easier.
  
## 4.1 Overview of Interfaces

The user clicks to the application. And when the login page opens, s/he must enter his/her email and password to the according fields. Then the system navigates to the main page of appropriate mode.

## 4.2 Mock-ups of System 

There are many example pages both Senior and Junior Consultant can see:

![ScoreTable](https://github.com/CankayaUniversity/ceng-407-408-Decision-and-Motivation-Support-System-for-Real-Estate-Consultants/blob/master/sdd_figures/ScoreTable.png)

_Figure 6  Sample Interface Design for The All User Score Table_

In the score table, user can see the points and the rankings of the consultants. To get to this page, user has to click on “Puan Tablosu” from the main page and gets access to the page shown on Figure 6. People who made up to first 3, are given a medal according to their place (1. Gold, 2. Silver, 3. Bronze). Figure 6 is an interface sample that we planned to use as the general screen design when the target image of a developer is scanned and identified in all consultant and manager page.

![Calendar](https://github.com/CankayaUniversity/ceng-407-408-Decision-and-Motivation-Support-System-for-Real-Estate-Consultants/blob/master/sdd_figures/Calendar.png)

_Figure 7  Sample Interface Design for The All Consultant Calendar Page_

All the consultants will add the events that required to be done to the calendar that is shown in Figure 7. The user can see the added events to any date and also can add new events to any given date. Figure 7 is an interface sample that we planned to use as the general screen design when the target image of a developer is scanned and identified in all consultant.

![MainPage](https://github.com/CankayaUniversity/ceng-407-408-Decision-and-Motivation-Support-System-for-Real-Estate-Consultants/blob/master/sdd_figures/MainPage.png)

_Figure 8  Sample Interface Design for The All Consultant Main Page_

Consultants will enter their own duty to the system under “Calendar” page. In the main page they can see the duties that are entered to the system as shown in the Figure 8. At the same time, the consultant will be able to see what needs to be done in order to reach the weekly goal at the top of the screen. The consultant can check the duty if its done and updates his/her weekly points. Figure 8 is an interface sample that we planned to use as the general screen design when the target image of a developer is scanned and identified in all consultant. 
## 4.3. Screen Objects and Actions

This part of the document will be determined and completed later.
# 5. REFERENCES
[1] "What is Scrum?", ​Scrum.org​, 2017. [Online]. Available: https://www.scrum.org/resources/what-is-scrum. [Accessed: 10- Dec- 2018]. 
