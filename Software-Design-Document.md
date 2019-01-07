# 1. Introduction
## 1.1. Purpose
The purpose of this Software Design Document is to provide details of the project “Decision and Motivation System for Real Estate Consultant Based on Data Analytics”. 
	The target audience is real estate consultants. Our project will help real estate consultants in decision making and keeping their motivation up. The real estate consultants will require decision support to whether accept or decline the portfolio. Also, newcomers to the field will require decision support in order to have an idea about the worth of the portfolio. Moreover, motivation is the essential key for the sales department in all companies. Therefore, to be able to sell a portfolio, the consultant should be motivated. 
	The goal of the project is to offer decision support and help real estate consultants to keep their motivation up in which will help with their portfolio sales. 
For a consultant, in order to profit from a portfolio, the consultant should have detailed information about the portfolio. Our project, steps in this stage to help the consultant about whether to accept the portfolio or not after the consultant gives the information about the portfolio to the system. The system will return the approximate value of the portfolio. Moreover, the consultant must be motivated in order to convince the customer to buy the portfolio. Therefore, if the consultant is not feeling motivated, the consultant can use the application to get motivated. The consultant will set goals for a daily and weekly basis. If a goal is completed, the consultant will earn points. At the end of the week, according to the rankings between all the consultants, badges will be given to the consultants.

## 1.2. Scope
This document is the design description of the project “Decision and Motivation System for Real Estate Consultant Based on Data Analytics”. To develop our application we will use Android Studio. In the application, there will be tabs for different purposes. The application will aim to help with decision making and motivation support.
In real estate to sell a portfolio, the consultants need to convince the customer that the portfolio is what they have been searching for. Every consultant has a unique way of selling a portfolio. However, in this process there is one essential thing, which is required, is keeping the motivation up. Moreover, some real estate consultants may need decision support in order to have a more detailed idea about the portfolio’s value. The goal of the project is to help real estate consultants with keeping their motivation up and offering them decision support. Achieving something increases the motivation of a human being. Therefore, in our project, we aim to motivate the real estate consultants by giving them badges according to their weekly rankings of goals completed. Moreover, real estate consultants are working in their specialized fields. However, when they get a portfolio out of their specialized fields, they require decision support to have an idea about the value of the portfolio. Therefore, we also aim to help consultants by offering them decision support for acc epting/rejecting a portfolio.
For the development, we have chosen Android Studio. Android Studio is an application development platform for Android devices. For the mobile part of the coding of the project Java language will be used develop a mobile application within the React Native framework in Android Studio. For web part of the project, Javascript will be used. Also for the data mining part of the project, Python will be used.

## 1.3. Glossary

## 1.4. Overview of Document
The SDD is divided into subsections. Chapters and brief content of the chapters are explained below.
Chapter 2 is the Architectural Design of System section in which the general architecture of the system is explained by the class diagrams, activity diagrams and the design elements of the system.
Chapter 3 shows the Database Diagram. The section will include tables and the relations between them.
Chapter 4 contains Graphical User Interface Design in which the design of the system is explained.
Chapter 5 is the section where the references that are used in the paper is stated.

## 1.5 Motivation
We are computer engineering students who are willing to learn new technologies and helping people. After our interview with real estate consultants, we saw that consultants need support in order to keep themselves motivated whereas the newcomers to the field or consultants who are working away from specialized fields require decision support to have backed up estimation of the portfolio. Therefore, we researched strategies to motivate a person. We found out that in order to motivate a human being, the easiest way is to make them feel like they achieved something or feel like being in a contest. Therefore we included the badge system in our application. Also, for decision support, we obtained data on previous sales in Ankara with all the information about the sales such as; value, location, size and many more. We used this data in order to offer decision support to consultants. Our aim is to help consultants while they are selling a portfolio.

# 2. Architecture Design

## 2.1. System Design Approach
During the process of this project, we decided to use scrum which is a framework within which people can address complex adaptive problems, while productively and creatively delivering products of the highest possible value[20]. To use this framework efficiently, we decided to split the development process into sprints which consist of the specific tasks. The sprint durations are in dynamic length because it is not desired to waste time on a task longer than needed. As predicted, they will last 30 days on average. When a sprint begins, the team starts to take all the responsibility and gathers up to discuss the current progress, brainstorm the solutions. When finishing the sprint, the team presents the part of a product completed to evaluate criteria in overall. Because we are developing a mobile-based system which mainly helps the real estate consultants, we always interact with the consultants. Thus, the requirements always change. It is easier to overcome the changing requirements of the customers with this development process. Because agile methodology is more communication-oriented, we have a chance to gather knowledge about the field we have a lack of experience. So, in the light of these facts, scrum/agile is suitable for our project.

The tasks in the Gantt Chart (Figure 5) as follows;
In the Documentation Process, firstly literature research is done. In this process, topics and projects about our project will be investigated. The topics to investigate are mobile apps and decision support, challenges for consultants, data mining in real estate, motivation and gamification. Moreover, meetings with different real estate consultants will be arranged to analyse the needs and functions of the project. SRS and SDD documents are written. Moreover, the web page of the project is designed.
During Sprint 1,  the database of the system will be designed and implemented. The tests will be handled to check the errors. At the end of the sprint, the essential part of the system which is database will be ready.
	During Sprint 2, the functions that are determined for consultants will be designed and implemented to the system. All of the pages will be improved and designed. Also, the testing of the improvements will be done. At the end of the sprint, we will be having an app that will perform consultant mode.
During Sprint 3, we will be working on the design and implementation of web module that will be used by admin. While doing this part, we will be using Javascript. In this part also data mining functions will be handled with Python.
During Sprint 4, we will be working on Manager mode. This mode is created to manage the registered consultants. We will be designing and implementing Manager mode in this sprint. While doing so, we will be using Android Studio. Therefore, we will be having an android app to perform management mode.
Lastly, we will be testing the code we wrote. Unit tests and improvements of errors will be done. During the delivery stage of the project, the project will be delivered to the real estate consultants after the supervisor’s evaluation.

### 2.1.1. Class Diagram
Figure 6 shows the class diagram of the mobile application of the system which describes the structure of the system by showing the system’s classes and relations between them. The main class of DMSS is User which defines attributes of a user in general. Manager and Consultant classes are specific types of the user which are inherited from User class. Manager and Consultant have all the attributes that User has but they have also specific attributes and functions. For example, Manager and Consultant both use functions login, register, showRankings and usePortfolioAnalysis. Moreover, Manager has a function called approveEvents which provides a manager to confirm the events that marked as completed by team members. The Team class consists of a manager and team members. The Event class is a representation of events that can be added and updated by consultants in the system. The Badge class has badgeID which is unique and the other attributes name, photoURL to identify badges in the system. The classes Event and Badge have an association relationship with the class Consultant.

Figure 7 shows the class diagram of the web application. Although the web application is a part of the system, the class diagrams of web and mobile application are shown as separated. Admin is the user of web module of the DMSS project. Admin can use functions displayResults, updateModel and updateDataset which are explained in details in SRS document of the project. The AnalysisResult class will keep the results of data analysis which is done with different algorithms different times. Keeping analysis results will provide trackable analysis to observe improvements of the model. There is an association relationship between Admin and AnalysisResult classes.

## 2.2. Architecture Design of System

According to the structured modularity in Figure 8, the system consists of web part for the admin mode, mobile part for manager and consultant mode module. Each one of them has their own functionality as seen. Because our project contains a part of new technology, data mining, the admin mode has a function related to it. The admin can see the results of the models created for portfolio analysis and compare the results of them to choose which one will be next for upcoming records. When a new record comes, the admin also can update the model. We didn’t gather all the mutual functions of manager and consultants but in both manager and consultant mode, the users can show rankings, edit profile and use portfolio analyzer. While the consultant can mark the event as “completed”, the manager of the team which the consultant belongs to can check whether the event has completed by the consultant or not.

### 2.2.1. User Management

This system is available for any types of users including the manager, consultant, and admin. While the operations of the manager and the consultant are handled at the mobile platform, the operations that concern the admin are handled in the web part. The details are given in the following sections.

### 2.2.2. Mobile Application
When manager or consultant clicks the application icon, s/he is welcomed at the sign in page. If the user is not registered before, s/he must click the “Üyeliğiniz yok mu? Yeni Üyelik!?” button to create an account. After clicking that button, s/he must provide the credentials. Then, the system will send an activation code to his/her email to successful register. Other than that if the user forgets his/her password the system allows setting a new one. If none of these situations occurs which means user successfully logins the system, s/he will be redirected to the page according to his/her authorization rights.

### 2.2.2.1 Consultant Mode

	Generally speaking, after the application activates the consultant mode, one of the functions that the consultant can do adding/updating an event. The plans may change in any time and the user must be able to change his/her plans accordingly. The, if the event is done by the consultant, s/he can mark the event as “completed”. If the conditions of any time of badges are satisfied, the consultant will earn a badge.  The other important functions that the system provides for consultants is allowing them to use the portfolio analysis. That is, when the properties of the real estate are provided by the consultant, the system will estimate a result that is related to the price of the house and how long it will take to sell that house. So that, the consultant can inference whether s/he must buy that portfolio or not. Besides that, the consultant edits his/her profile and change the preferences.

### 2.2.2.2. Manager Mode
Managers can also edit their profiles, show rankings and use portfolio analyzer. But in addition to that, our system will form teams within the office. The team will consist of a manager and several consultants. The managers will be chosen randomly and in charge of approving the events that have been marked as “completed” by their team members. And every week, the system will refresh itself and maybe new groups will be formed with new managers. The reason behind this logic is that the consultants should not belong to just a team so that s/he can communicate with his/her colleagues.

### 2.2.3. Web Application
By using web applications, the admin can now develop and operate simpler and achieve his/her objectives much faster without idling around.
### 2.2.3.1 Admin Mode
	Since the data mining part of the system is being done with different kinds of models, when the admin logins to the system, s/he can keep track of the results of these models and choose the next one based on their accuracies. S/he can also insert a new row(s) to the model and update it.

### 2.2.4. Activity Diagram

Figure 9 shows how the system works as an activity diagram. First of all, the users are all predefined in the database as the consultant or the manager. All users are welcomed in the login page when they click the application. After the successful login, the user is redirected to the main page that they are assigned to. For the sake of simplicity, only one of the most important functions of each user is shown in the diagram. For example, the manager can show the rankings within an interval of time. The consultant can add and save an event after giving details like deadlines and the type of the event. Meanwhile, the admin can update a property of a specific model in the web part of the system.

# 3. Database Diagram
This figure is a representation of the database design of DMSS. It is consists of tables that stores information in a structured way and relations between tables. The mobile application of the DMSS system has two different types of user and the main focus of the system is User. All the other tables are associated with the User table from a different perspective. The User table keeps information that defines users with their attributes such as name, surname, email etc. The userID is a unique key that is assigned to the user by the system in the registration step. The table UserType keeps user types which are shown in the User table as a foreign key. Table Event keeps all events that are created by the consultant. Like UserType the EventType table keeps types that an event can have. Table Team keeps the team information which consists of a manager and several consultants. The table Badge is storage of badge data that consists of image and name of the badge. Lastly, the GainedBadge table will keep records of badges that a user gains. 

# 4. Graphical User Interface Design
Designing an interface is a tough part of a system. It is important to design an interface which operates every function without conflict as well as is pleasing to the eye. When we designed this interface for the real estate consultants, we considered many qualifications. We tried to clarify everything by adding descriptions and explanations enough but also tried to keep it concise in order for real estate to spend too much time reading so much text. Also, we tried to implement all the functions in a proper way such that different buttons, tabs, icons, and other interface elements are introduced for real estate consultants to recognize them as they stand for a different context. While we were doing that, we considered the maintainability and did everything in the template form so that when we arrange the whole system with upcoming requirements, it could be easier.

## 4.1. Overview of Interfaces
The user clicks to the application. And when the login page opens, s/he must enter his/her email and password to the according to fields. Then the system navigates to the main page of appropriate mode.

## 4.2. Mock-ups of System
There are many example pages consultants can see:

In the score table, the user can see the points and the rankings of the consultants. To get to this page, the user has to click on “Puan Tablosu” from the main page and gets access to the page shown in Figure 11. People who made up to first 3, are given a medal according to their place (1. Gold, 2. Silver, 3. Bronze).


All the consultants will add the events that required to be done to the calendar that is shown in Figure 12. The user can see the added events to any date and also can add new events to any given date.

Consultants will enter their own duty to the system under the “Calendar” page. On the main page, they can see the duties that are entered into the system as shown in Figure 13. At the same time, the consultant will be able to see what needs to be done in order to reach the weekly goal at the top of the screen. The consultant can check the duty if its done and updates his/her weekly points.

## 4.3. Screen Objects and Actions
This part of the document will be determined and completed later.

# 5. References
S. Skripak, Fundamentals of Business. Blacksburg, VA: Virginia Tech University Libraries, 2016.

Richard M. Ryan and Edward L. Deci, “Intrinsic and Extrinsic Motivations: Classic Definitions and New Directions,” Contemporary Educational Psychology, vol. 25, no.1, pp. 54-65, 2000.

K. Burton, “A Study of Motivation: How to Get Your Employees Moving,” SPEA Honors Thesis
Spring 2012.

N. Obiekwe, “Employee Motivation and Performance. Centria University of Applied Sciences,"
2016.

M. Tröndle, “Gamification - Does it lead to higher motivation?”, 2016.

A. L. Negruşa, V. Toader, A. Sofică, M. F. Tutunea and R. V. Rus, “Exploring Gamification Techniques and Applications for Sustainable Tourism,” Sustainability, vol. 2015, no.7, pp. 11160-11189, 2015.

M. Froling and Jonas Nabseth, “An approach on designing gamification for a mobile application,”
2017.

D. M. R. Islam and T. Mazumder, "Mobile Application and Its Global Impact," International Journal of Engineering and Technology, vol. 10, no. 06, pp. 72-78, 2010.

M. A. Tornetta and P. Meeting, “REAL ESTATE SEARCH AND LOCATION”. Patent 5,032,989, 1991.

E. Hromada, “Real estate valuation using data mining software,” Procedia Engineering, vol. 164, pp. 284-291,2016.

F. Provost and T. Fawcett, “Data Science and Its Relationship to Big Data and Data-Driven Decision Making,” Big Data, vol. 1, 2013.

R. Valverde, “A Risk Management Decision Support System for the Real Estate Industry,”
International Journal of Information and Communication Technology Research, vol. 1.

X. G. LI and Q. M. LI, “THE APPLICATION OF DATA MINING TECHNOLOGY IN REAL,” 2006.

"Data Never Sleeps 6 | Domo", Domo.com, 2018. [Online]. Available: https://www.domo.com/learn/data-never-sleeps-6. [Accessed: 21- Oct- 2018].

R. Hema. and N. Malik, “Data mining and business intelligence,” In Proceedings of the 4th
National Conference. 2010

Abdussalm P. K, “Data Mining for Business Intelligence,” International Journal of Engineering and Management Research (IJEMR), pp. 121-127, 2017.

Fayyad, U., Piatetsky-Shapiro, G., and Smyth, P, “From data mining to knowledge discovery in databases,” AI magazine.

"Automated Valuation Model - AVM", Investopedia, 2018. [Online]. Available: https://www.investopedia.com/terms/a/automated-valuation-model.asp. [Accessed: 21- Oct- 2018].

"Big Data Applications in Real Estate Analysis", codeburst, 2018. [Online]. Available: https://codeburst.io/big-data-applications-in-real-estate-analysis-502accc54dc8. [Accessed: 21- Oct- 2018].

"What is Scrum?", ​Scrum.org​, 2017. [Online]. Available: https://www.scrum.org/resources/what-is-scrum. [Accessed: 10- Dec- 2018]. 


