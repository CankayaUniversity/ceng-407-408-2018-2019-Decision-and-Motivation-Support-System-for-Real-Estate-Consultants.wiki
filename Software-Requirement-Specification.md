# 1. Introduction
This document is the software requirement specification document for the Decision
and Motivation Support System (DMSS) for Real Estate Consultants based on Data Analytics
Project. This system is a software that real estate consultants can use in order to motivate
themselves and to get support for their decision-making processes.
## 1.1 Purpose
The purpose of this document is to outline requirements for the DMSS. This
document describes the general concept and explains the required features of the system. It
describes the interfaces, user characteristics, functionalities, and constraints of the system to
make the specifications confirmed and to make a reference for the development phase of the
system.
## 1.2 Scope
Motivation is what increases the efficiency of the worker. Decision making is also important
for both the worker and the company since making right decisions increases the motivation of the
worker. Moreover, the motivated worker gives the right decisions while trying to reach his/her aim.
Therefore, the purpose of this project is to help real estate consultants with the challenges they face
with a mobile application.

DMSS is a mobile-based system. Also, DMSS aims to help with their decision-making
process while increasing the motivation of the real estate consultant. Real estate consultants will be
able to see motivative quotes which have background images that are inspiring. Also, the consultants
will be able to see their badges that they earned and the ranking among them in order to see the
results and get motivated. Also, real estate consultant will be able to get help while deciding whether
to accept the portfolio or not. This process will be done as after the information of the portfolio is
entered to the application, the application will give a message to the consultant about whether it is
profitable or not. Meanwhile, the manager can evaluate the CV of the applicants by using the
decision-making module to employ. If there is a new consultant, to help him/her to get used to with
the mechanism of the works via assigning a buddy to him/her. There is also a framework in which
consultants cannot see whereas the manager can. In this framework, the manager can see the sales of
the consultant. Therefore, the system will hold the portfolios of the consultants and the contracts
between lot owners and the consultants.

The objective of the DMSS is to help real estate consultants with the decision-making process
and to increase their motivation with making decision-making process efficient while easing getting
motivated. The users of the DMSS are real estate consultants and managers.

## 1.3 Definitions, Acronyms, and Abbreviations
![Definitions-Acronyms-Abbreviations-Table](https://github.com/CankayaUniversity/ceng-407-408-Decision-and-Motivation-Support-System-for-Real-Estate-Consultants/blob/master/srs_figures/figure1-Definitions-Acronyms-Abbreviations-Table.png)

_Definitions Acronyms Abbreviations Table_

## 1.4 Overview
This SRS is divided into subsections. Part 2 is Overall Description of the SRS and it
has a general concept, user types to understand the project more specifically.
Section 3. Specific Requirements defines both functional and performance
requirements of the system in more detail. In order to understand the functions that the
different users use, use-case diagrams are shown in the section.
At last, section 4 is the Supporting Information where appendix and additional
information is stated.
# 2. Overall Description
The following section and subsections present an overall description of the DMSS. In
particular, the product has been put into perspective through a detailed assessment of the
system, user, and hardware interfaces.
## 2.1 Product Perspective
DMSS is to help real estate consultants with the decision-making process and to increase their
motivation with making decision-making process efficient while easing getting motivated.
### 2.1.1 User Interfaces
There are many frames in the system to interact with different user types. In the
current process of the project, the interfaces are not defined except login frame of the
application, which all the user types in the system have access as in the same way. The
interface flow diagram of login screen is shown in Figure 1.
![](https://github.com/CankayaUniversity/ceng-407-408-Decision-and-Motivation-Support-System-for-Real-Estate-Consultants/blob/master/srs_figures/figure2-User-Interface-Flowchart-for-Login-Screen.png)

_Figure 1. User Interface Flowchart for Login Screen_

In the login screen, there are email and password fields for the user to login. In the login
frame, the user is expected to enter his email and password, then submit to login. If the email and
password is correct, then home frame is opened to access the functionalities of the home frame. If the
input is not correct, then the system gives an error and requests the input again.

If the user is not a member yet, he can choose “Üyeliğiniz yok mu? Yeni Üyelik!”
frame, the user enters his information and registers to the system after confirmation code is
entered to the system that is sent to the mail.

If the user forgets his password, he can choose to go forget password frame, the user
enters his email address that he is registered to the system and a confirmation email is sent to
the user by the system. After that, if the account is confirmed, the user can change his
password and login to the system. Otherwise, an error page is opened to inform the user.

### 2.1.2 Hardware Interfaces
The mobile application will need to work on both iOS and Android platform.
However, the interfaces on both of the platforms will be exactly the same.

## 2.2 Product Functions
DMSS will be available for three different roles which are consultant, manager and
senior consultant. Functions of the application will differ from user type to user type. All user
types will be able to login to the application with their RE/MAX email and password. Also,
all the users will be able to see the ranking frame. The application allows consultants to see
motivative quotes, scan contracts, adding reminder/event to a calendar, set goals, editing
profile, moderate settings. The application allows managers to assign the buddy to a new
consultant. The application will allow senior consultants to see buddy information in which
will be able to assign tasks to the consultants. Also, senior consultants will be able to see all
the pages in which consultants can see.
## 2.3 User Characteristics
DMSS will be used by three different kinds of users which are consultant, manager
and senior consultant.

**Consultant:** The consultants are newcomers to RE/MAX. They can be assigned to a task by a
senior consultant in which is assigned as a buddy by a manager.

**Manager:** The managers are the most authorized member of the application. They can assign
senior consultants as a buddy to a consultant to help them for getting used to the field.

**Senior Consultants:** The senior consultants are senior RE/MAX consultants. The only
difference between a consultant and a senior consultant is that a senior consultant can give
tasks to his buddy in which is a consultant in which is assigned by the manager.
## 2.4 Assumptions and Dependencies
DMSS assumes that the application will be run on iOS and Android devices. Users are
expected to be connected to the internet since the data will be stored on a server.
# 3. Specific Requirements
In this section, functional and performance requirements and software system
attributes of the system will be investigated in more detail. Use-Case diagrams will be used in
order to support functional requirements.
## 3.1 Functional Requirements
Below, a use case diagram of the DMSS is shown with users of the system and main
functionalities they use. Each functionality is explained in the next subsection.

![Use Case Diagram for main functions of the Application](https://github.com/CankayaUniversity/ceng-407-408-Decision-and-Motivation-Support-System-for-Real-Estate-Consultants/blob/master/srs_figures/figure3-main-function-use-case-diagram.png)

_Figure 2. Use Case Diagram for main functions of the Application_

### 3.1.1 Register and Login to the System
**3.1.1.1** The application is available for managers, consultants and senior consultants.

**3.1.1.2** The account will be verified by the code that is sent to a registering user and
asked on the next frame. If the user enters the correct verification code, the account is
verified.

**3.1.1.3** The user shall login to the system with their RE/MAX email address and password.

**3.1.1.4** The user can change his password when requested.

**3.1.1.5** The user can ask for his password if he forgets it. The email is asked and the
password change mail is sent to the user.

### 3.1.2 Show Weekly/Monthly Rankings
**3.1.2.1** The user will be able to see the ranking among all the consultants and senior
consultants to see who profited at most.

### 3.1.3 See Motivative Quotes
**3.1.3.1** The consultants and senior consultants will be able to see motivative quotes in order
to increase their motivation.

### 3.1.4 Earn Badges
**3.1.4.1** The consultants and senior consultant will be able to earn badges according to their
performance.

### 3.1.5 Scan Contracts
**3.1.5.1** The consultants and senior consultants will be able to scan the contracts they made
with the lot/house owners.

### 3.1.6 Add Reminder/Event to a Calendar
**3.1.6.1** The consultants and senior consultants will be able to set events on the desired
date.

**3.1.6.2** When the date comes, the application will remind the consultant and senior
consultants the event.

**3.1.6.3** The calendar will be in interaction with the set goal function. For instance, if
the goal of the consultant is to “meet with 5 people”, if the calendar has a “meet with …” as
an event and if the event is successfully done. The goal will be updated to say “meet with 4
people”.

### 3.1.7 Set Goal
**3.1.7.1** The consultants and senior consultants will be able to set goals for themselves.

**3.1.7.2** If the goal is completed, the consultant or senior consultant will be
congratulated.

### 3.1.8 Edit Profile
**3.1.8.1** The users will be able to change the information they provided while
registering to the account.

### 3.1.9 Moderate Settings
**3.1.9.1** The user will be able to change the preferences of the application such as;
Notifications On/Off

### 3.1.10 Assign Task to a Buddy
**3.1.10.1** Senior consultants will be able to assign tasks to their buddy and monitor their
progress.

### 3.1.11 Complete Goal
**3.1.11.1** The consultant will be able to check and mark the task as “completed” that is
set as a task by their buddy.

### 3.1.12 Evaluate CV of the Applicants
**3.1.12.1** The CV of the applicants will be evaluated by the application to decide
whether on accepting or declining the applicant to help the manager.

### 3.1.13 Use Portfolio Analyzer
**3.1.13.1** The portfolios will be evaluated by the application to decide whether on accepting or
declining the portfolio to help the consultants.

## 3.2 Performance Requirements
**3.2.1** The contract scan should be done in less than 60 seconds.
## 3.3 Software System Attributes
### 3.3.1 Reliability
Reliability is one of the key elements of DMSS. Therefore, stored data in the system
should be available for long-term and the data should be stored in a right way. For instance,
since the data will be stored on English based letters, there can be a corruption in Turkish
names/addresses.
### 3.3.2 Availability
Since the consultants and senior consultants will also be doing field searches for
possible portfolios the application must be available for them on anywhere in any time.
### 3.3.3 Security
Security is one of the key elements of DMSS. Therefore, the data entered to the
system should be stored and backed-up in case of a loss of data. Also, the stored data should
not be leaked in any way.
### 3.3.4 Maintainability
DMSS must be open to changes. Since the world is evolving in a fast manner, there
are changes occurring in every part of life. Therefore, the application must be updated and
adapted to these changes.
# 4. Supporting Information
In this SRS, IEEE Recommended Practice for Software Requirements Specifications
template is used as a format reference.