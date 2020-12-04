# Software Requirements Specification


* Ecem Emiroğlu	201611018
* Ayşe Simge Almaş 201432005
* Kaan Kalan 201611032
***
# 1.Introduction
This document describes the project called risk management training with simulators for a glass production factory. This project simulates the risks that can occur in a glass factory. It aims to provide employees with experience in reducing risks. This document has a detailed description of the requirements of the M-Risk application.
## 1.1  Purpose
The main purpose of the document is to explain the Risk management simulation called M-Risk. This program simulates the risks that may occur in the glass factory environment.  This simulation aims to educate employees about the risks. This document contains specific information about the requirements for the M-Risk. Defined constraints and recommendations indicate the desired software functionality. It defines the technical details, data streams and use cases to implement the project. The document is clarified to implementation requirements of the VR risk management project.
## 1.2 Scope of Purpose
The concept of risk management is becoming more important in the business world. This concept must be explained to all kinds of personnel groups. Today’s popular learning methods in business like symposiums, workshops are limited methods instead of VR technology. The knowledge that learned with these techniques can be too temporal. The listeners can remember only 10% of the information after 72 hours. On the other hand, when simulations are used, this rate can be 80% even after 6 months. 
The purpose of the M-Risk application, bring personnel risk management education in the most efficient way by using VR technology. This technology allows users to test and practice themselves infinite time without face with these risks in real life. Also, the M-Risk application can use by the managers to evaluate the employers’ knowledge. To perform the simulation Oculus Quest 2 going to be used. The simulation will have 2 modes and 2 kinds of users.
The users are going to be Admins and Personnel. Admin is responsible to add delete and update the User and evaluate the users’ results. As a second person, personnel is the main character of the simulation. Personnel performs the tasks or practices the risk management skill. In addition, modes will be training and scenario. The scenario has the storyline and personnel make real the tasks in that mode. In the training mode, the abilities of the simulation character or interacting with pannels are taught to personnel. This mode can thinkable as a first look to the simulation. 

## 1.3 Glossary
![G](https://user-images.githubusercontent.com/68256356/101110875-0b69c580-35eb-11eb-8768-301d04bb7f24.PNG)

## 1.4 Overview
This document has three main sections, sections are shown by numbering. The first
chapter is Introduction, it explains the main idea, purpose, scope of this project and the
definitions of the keywords in the project.
The second part, Overall Description, includes the features of the product, the stages
of the product development, and the user features and restrictions.
The 3rd section, the requirement specification section, details the performance
requirements and functional requirements of the project, the functions and restrictions that
users using the system can use.
There are the last part and the references section where the sources are indicated.
# 2.Overall Description
In this part, the user and system interfaces and perspectives of the virtual reality risk
management simulation are explained in detail.
## 2.1 Product Perspective
M-Risk provides a real environment for glass production conditions. And it is a
simulation that provides training to avoid the risks that may occur during production. This
project consists of two parts. Training mode is the practice of learning about the production
environment at the factory. Scenario mode is the environment where production begins and
risks occur. The application that users are trained against the risks. This project is a VR
based project.
## 2.2 Development Methodology
It is planned to use the scrum method in this project. Scrum; Agile is one of the
project management methodologies. Agile project development was preferred as their
requirements could change.
Requirements from business units are determined by the project owner. Lists
requirements in order of importance to the product backlog. The project owner can add or
remove backlogs according to changing needs. Thus, changes can be made at every stage.
The project is divided into small parts called sprints. All activities are sprinted. Each sprint
has an average equal repetition time. The development team must hold a meeting every
day. The scrum board is the area where the work to be done in the sprint is managed. All
tasks to be done are placed under the To-Do section. When the developer starts its task, it is
brought to the In Progress section. If the Task is ready for testing, it is brought to the Testing
area. If successful in the test, development is brought to the Done section. If the findings are
found in the test, they are taken back to the In Progress area. In the scrum meetings, the
places of these items are changed according to their status. There are three steps consisting
of Software Team, Product Owner and Scrum Master. The product owner makes
communication between the software team and the business unit. Creates a backlog
according to the project. Scrum Master removes situations that prevent the team from
working efficiently. Software Teams are the people who will complete all the work included in
a Sprint. At the end of the sprint, part of it is complete and is planned to be submitted to the
customer for verification. When these situations are taken into consideration, Scrum had
been chosen as the most applicable development method for this project.
## 2.3 User Characteristic
In the M-Risk application, there are 2 types of users interact with simulation, admins,
and personnel.
Admins must be authorized people about risk management because they are
expected to evaluate personnel scores. Also, admins have to know Turkish because of the
simulation language.
Personnel must be glass factory’ employers who are expected to evaluate their
knowledge about risk management. In addition, they are expected to know Turkish and to
take the train at training mode to get knowledge about the simulation.
# 3. Requirements Specification
## 3.1 External Interface Requirements
### 3.1.1 User interfaces
The user interface going to be worked on computers that have a connection with VR
glass.
### 3.1.2 Hardware interfaces
The requirements of simulation is a VR glass-like Occulus or HTS Vive or various
similar devices. Also, it requires 1 USB cable for connection.
### 3.1.3 Software interfaces
There are no external software interface requirements.
### 3.1.4 Communications interfaces
There are not external communication interface requirements.
## 3.2 Functional Requirements
### 3.2.1 Home Screen Use Case
**Use Case:**
* Login to application
* Admin entrance
* User entrance
* Exit from application

**Diagram**

![f1](https://user-images.githubusercontent.com/68256356/101111296-ecb7fe80-35eb-11eb-923b-b512b2993905.PNG)

_Figure 1: Home Screen Use Case Diagram_
**Brief Description**
1. When .exe file(application) opens, Home Screen is shown to users and admins.
1. Admin enters and can show their self-screen.
1. The user enters and shows their options.
1. Consumers can exit.
### 3.2.2 Admin Use Case
**Use Case:**
* Register new user
* Unregister a user
* Accessing records of performance records
	**Diagram**














