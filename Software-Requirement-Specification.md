# 1. Introduction
This document is the software requirement specification document for the Decision and Motivation Support System (DMSS) for Real Estate Consultants based on Data Analytics Project. This system is a software that real estate consultants can use in order to motivate themselves and to get support for their decision-making processes.

## 1.1. Purpose

The purpose of this document is to outline requirements for the DMSS. This document describes the general concept and explains the required features of the system. It describes the interfaces, user characteristics, functionalities, and constraints of the system to make the specifications confirmed and to make a reference for the development phase of the system.

## 1.2. Scope 

Motivation is what increases the efficiency of the worker. Decision making is also important for both the worker and the company since making right decisions increases the motivation of the worker. Moreover, the motivated worker gives the right decisions while trying to reach his/her aim. Therefore, the purpose of this project is to help real estate consultants with the challenges they face with a mobile application.
DMSS is a mobile-based system. DMSS aims to help with their decision-making process while increasing the motivation of the real estate consultant. Moreover, the consultants will be able to see the badges that they earned and the ranking among them in order to see the results and get motivated. Also, real estate consultant will be able to get help while deciding whether to accept the portfolio or not. This process will be done as after the information of the portfolio is entered to the application, the application will give a message to the consultant about whether it is profitable or not. There is also a framework in which consultants cannot see whereas the manager can. In this framework, the manager can see the scores of the consultant. Therefore, the system will hold the portfolios of the consultants.
DMSS also has a web-based module which is for admin. S/he can manage the decision support part of the application by updating or displaying the existing models. 
The objective of the DMSS is to help real estate consultants with the decision-making process and to increase their motivation by making decision-making process efficient while easing getting motivated. The users of the DMSS are real estate consultants and managers.

## 1.3. Definitions, Acronyms, and Abbreviations

![](https://github.com/CankayaUniversity/ceng-407-408-Decision-and-Motivation-Support-System-for-Real-Estate-Consultants/blob/master/figures/srs_glossary.png)

## 1.4. Overview

This SRS is divided into subsections. Part 2 is Overall Description of the SRS and it has a general concept, user types to understand the project more specifically.
Section 3. Specific Requirements defines both functional and performance requirements of the system in more detail. In order to understand the functions that the different users use, use-case diagrams are shown in the section.
At last, section 4 is the Supporting Information where additional information is stated.

# 2. Overall Description

The following section and subsections present an overall description of the DMSS. In particular, the product has been put into perspective through a detailed assessment of the system, user, and hardware interfaces.

# 2.1. Product Perspective

DMSS is to help real estate consultants with the decision-making process and to increase their motivation with making decision-making process efficient while easing getting motivated.

### 2.1.1. User Interfaces

There are many frames in the system to interact with different user types. In the current process of the project, the interfaces are not defined except the login frame of the application, which all the user types in the system have access as in the same way. The interface flow diagram of the login screen is shown in Figure 2.

![](https://github.com/CankayaUniversity/ceng-407-408-Decision-and-Motivation-Support-System-for-Real-Estate-Consultants/blob/master/figures/flowchart.png)

_Figure 2. User Interface Flow for Login Screen of DMSS_

In the login screen, there are email and password fields for the user to login. In the login frame, the user is expected to enter his email and password, then submit to login. If the email and password are correct, then the home frame is opened to access the functionalities of the home frame. If the input is not correct, then the system gives an error and requests the input again. 
If the user is not a member yet, s/he can choose “Üyeliğiniz yok mu? Yeni Üyelik!” frame, the user enters his information and registers to the system after confirmation code is entered to the system that is sent to the mail. 
If the user forgets his password, s/he can choose to go forget password frame, the user enters his email address that he is registered to the system and a confirmation email is sent to the user by the system. After that, if the account is confirmed, the user can change his password and login to the system. Otherwise, an error page is opened to inform the user.

### 2.1.2. Hardware Interfaces
The application will need to work on mobile devices. However, the interfaces on both of the platforms will be exactly the same. Also, there will be a web page for admins which is displayed in browsers like Google, Firefox.

## 2.2. Product Functions

DMSS will be available for two different roles which are consultant and manager. Functions of the application will differ from user type to user type. All user types will be able to login to the application with their estate email and password. Also, all the users will be able to see the ranking frame. The application allows consultants to see adding reminder/event to a calendar, set goals, editing profile, moderate settings.

## 2.3. User Characteristics

DMSS will be used by three different kinds of users which are consultant, manager and admin.
Consultant: The consultants are the people joined to this real estate. They earn scores by completing the weekly/daily goals. And they use the decision support system to decide which real estate s/he may buy.
Manager: The managers are the most authorized member of the application. Every week the manager is determined by the system randomly and in charge of checking the completion of the events of his/her team members. 
Admin: The admins can manage the decision support module of the application by updating or displaying the existing models, selecting algorithms and evaluating the accuracy metrics.

## 2.4. Assumptions and Dependencies

DMSS assumes that the application will run on mobile devices. Users are expected to be connected to the internet since the data will be stored on a server. Web module will be run on browsers.

# 3. Specific Requirements
 
In this section, functional and performance requirements and software system attributes of the system will be investigated in more detail. Use-Case diagrams will be used in order to support functional requirements.

## 3.1. Functional Requirements of Mobile Application

Below, a use case diagram of the DMSS is shown with users of the system and main functionalities they use. Each functionality is explained in the next subsection.

![](https://github.com/CankayaUniversity/ceng-407-408-Decision-and-Motivation-Support-System-for-Real-Estate-Consultants/blob/master/figures/UseCase1-V3.png)

_Figure 3. Use Case Diagram for main functions of Mobile Application_

### 3.1.1. Register and Login to the System
* The application is available for managers and consultants.
* The account will be verified by the code that is sent to a registering user and asked on the next frame. If the user enters the correct verification code, the account is verified.
* The user shall login to the system with their estate email address and password.
* The user can change his password when requested.
* The user can ask for his password if he forgets it. The email is asked and the 
password change mail is sent to the user.

### 3.1.2 Show Weekly/Monthly Rankings
* The user will be able to see the ranking among all the consultants to see who profited at most.

### 3.1.3. Add Reminder/Event to a Calendar
* The consultant will be able to set events on the desired date.
* When the date comes, the application will remind the consultant about the event.  
* The calendar will be in interaction with the set goal function. For instance, if the goal of the consultant is to “meet with 5 people”, if the calendar has a “meet with …” as an event and if the event is successfully done. The goal will be updated to say “meet with 4 people”.
### 3.1.4. Approval of the Events
* The manager who is assigned the team checks whether his/her team members have completed their events. If they have, the manager gives the approval.
### 3.1.5. Edit Profile
* The user will be able to change the information they provided while registering to the account.
### 3.1.6. Moderate Settings
* The user will be able to change the preferences of the application such as; Notifications On/Off.
### 3.1.7 Complete Event
* The consultant will be able to check and mark the event as “completed”.
### 3.1.8 Use Portfolio Analyzer
* The portfolios will be evaluated by the application to decide whether on accepting or declining the portfolio to help the consultant.
## 3.2 Functional Requirements of Web Application
Below, a use case diagram of the web module of DMSS is shown with the user of the system and the main functionalities they use. Each functionality is explained in the next subsection.

![](https://github.com/CankayaUniversity/ceng-407-408-Decision-and-Motivation-Support-System-for-Real-Estate-Consultants/blob/master/figures/UseCase2-V3.png)

_Figure 4. Use Case Diagram for main functions of Web Application_

### 3.2.1. Display Results
* The admin can display the statistical results such as accuracy, recall and the precision values of the existing models used for decision support.
### 3.2.2. Update Model
* After displaying accuracies of the models which are constructed with different algorithms the admin can decide whether which model will be used for upcoming data.
### 3.2.3. Update Dataset
* It is nonsense to update the dataset with only one transaction simultaneously with the mobile application. So as the data grows the admin can update the dataset within different intervals of time to improve the accuracy of the model.
## 3.3. Performance Requirements
The data analysis should be done in less than 60 seconds.
## 3.4. Software System Attributes
### 3.4.1. Reliability
Reliability is one of the key elements of DMSS. Therefore, stored data in the system should be available for long-term and the data should be stored in the right way. For instance, since the data will be stored on English based letters, there can be corruption in Turkish names/addresses.
### 3.4.2. Availability
Since the consultants will be doing field searches for possible portfolios the application must be available for them on anywhere in any time.
### 3.4.3. Security
Security is one of the key elements of DMSS. Therefore, the data entered to the system should be stored and backed-up in case of a loss of data. Also, the stored data should not be leaked in any way.
### 3.4.4 Maintainability
DMSS must be open to changes. Since the world is evolving in a fast manner, there are changes occurring in every part of life. Therefore, the application must be updated and adapted to these changes. The admin can improve the model with upcoming data.
# 4. Supporting Information
In this SRS, IEEE Recommended Practice for Software Requirements Specifications template is used as a format reference.
