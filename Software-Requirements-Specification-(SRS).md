# Software Requirements Specification

**[1. Introduction](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Risk-Management-Training-with-Simulations-for-a-Glass-Production-Factory/wiki/Software-Requirements-Specification-(SRS)#1introduction)**
* [1.1 Purpose](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Risk-Management-Training-with-Simulations-for-a-Glass-Production-Factory/wiki/Software-Requirements-Specification-(SRS)#11--purpose)
* [1.2 Scope of Purpose](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Risk-Management-Training-with-Simulations-for-a-Glass-Production-Factory/wiki/Software-Requirements-Specification-(SRS)#12-scope-of-purpose)
* [1.3 Glossary](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Risk-Management-Training-with-Simulations-for-a-Glass-Production-Factory/wiki/Software-Requirements-Specification-(SRS)#13-glossary)
* [1.4 Overview](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Risk-Management-Training-with-Simulations-for-a-Glass-Production-Factory/wiki/Software-Requirements-Specification-(SRS)#14-overview)

**[2. Overall Description](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Risk-Management-Training-with-Simulations-for-a-Glass-Production-Factory/wiki/Software-Requirements-Specification-(SRS)#2overall-description)**
* [2.1 Product Perspective](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Risk-Management-Training-with-Simulations-for-a-Glass-Production-Factory/wiki/Software-Requirements-Specification-(SRS)#21-product-perspective)
* [2.2 Development Methodology](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Risk-Management-Training-with-Simulations-for-a-Glass-Production-Factory/wiki/Software-Requirements-Specification-(SRS)#22-development-methodology)
* [2.3 User Characteristic](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Risk-Management-Training-with-Simulations-for-a-Glass-Production-Factory/wiki/Software-Requirements-Specification-(SRS)#23-user-characteristic)

**[3. Requirements Specification](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Risk-Management-Training-with-Simulations-for-a-Glass-Production-Factory/wiki/Software-Requirements-Specification-(SRS)#3-requirements-specification)**
* [3.1 External Interface Requirements](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Risk-Management-Training-with-Simulations-for-a-Glass-Production-Factory/wiki/Software-Requirements-Specification-(SRS)#31-external-interface-requirements)
* [3.2 Functional Requirements](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Risk-Management-Training-with-Simulations-for-a-Glass-Production-Factory/wiki/Software-Requirements-Specification-(SRS)#32-functional-requirements)
* [3.3 Performance Requirements](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Risk-Management-Training-with-Simulations-for-a-Glass-Production-Factory/wiki/Software-Requirements-Specification-(SRS)#33-performance-requirement)
* [3.4 Software System Attributes](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Risk-Management-Training-with-Simulations-for-a-Glass-Production-Factory/wiki/Software-Requirements-Specification-(SRS)#34-software-system-attributes)
* [3.5 Safety Requirements](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Risk-Management-Training-with-Simulations-for-a-Glass-Production-Factory/wiki/Software-Requirements-Specification-(SRS)#35-safety-requirement)

**[4. Referances](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Risk-Management-Training-with-Simulations-for-a-Glass-Production-Factory/wiki/Software-Requirements-Specification-(SRS)#4references)**



***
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

![F2](https://user-images.githubusercontent.com/68256356/101111566-84b5e800-35ec-11eb-8b23-5320865943c6.PNG)

_Figure 2. Admin Use Case Diagram_

**Brief Description**

The system is not open to users outside the factory. Admin can add and delete users to the system. The system of the users does not have this authority.
1. This page starts with admin running the system.
1. There are 3 options displayed on the screen, "Create a new user", "Delete existing user record", and "view performance reports".
1. If admin chooses “Register new user” option
	1. 3.1 Admin takes the name and surname of the new user and registers them.
1. If admin chooses “Unregister a user” option
 	1. 4.1 Admin deletes the user's information.
1. If admin chooses “Access records” option
 	1. 5.1 Admin is viewing the records of the results users get when they complete the system.

### 3.2.3 Personnel Use Case
**Use Case:**

* Choose Scenario
* Display Options
* Move
* Hold Object
* Drop Object

**Diagram**

![F3](https://user-images.githubusercontent.com/68256356/101111670-b62eb380-35ec-11eb-9dc4-67c33885016f.PNG)

_Figure 3. Personnel Use Case_

**Brief Description**

Figure 3 is the staff usage mode. This diagram shows what the staff can do in simulation.
1. 	Personnel can choose a scenario from a list of scenarios.
2. 	The personnel can change their personal appearance.
3. 	The personnel can move in the glass factory.
4. 	The personnel can hold objects in the environment.
5. 	Personnel can drop objects.


###  3.2.4 Training Mode Use Case
**Use Case:**
* Move
* Hold Object
* Drop Object
* Take Quiz 
* Answer Questions 

**Diagram:**

![F4](https://user-images.githubusercontent.com/68256356/101111745-e4ac8e80-35ec-11eb-8559-8e20e6f2e55e.PNG)

_Figure 4.Training Mode Use Case_

**Brief Description**

Personnel is trained on risks. Then they will take a quiz about education.
1. 	Personnel enters the simulation environment.
2. 	Personnel can move around the factory.
3. 	Staff can pick up objects.
4. 	Staff can drop objects.
5. 	Personnel are trained about situations that may pose a risk.
6. 	A quiz is made to the staff after training.
7. 	If the staff fails the quiz, they are retrained.
8. 	According to the score, the scenario can pass.
 ### 3.2.5 Scenario Mode Use Case

**Use Case:**
* View Objective Panel
* Movement
* Hold Object
* Drop Object
* Display Score

**Diagram**

![F5](https://user-images.githubusercontent.com/68256356/101111822-0c9bf200-35ed-11eb-927e-a104a6378c4e.PNG)


_Figure 5: Scenario Use Case_

**Brief Description**

In the scenario mode, the user proceeds by completing three different scenarios, with each scenario, the user's different risk management competencies are measured. The user is assigned instructions and tasks, tests are made to measure its competence, thus its performance is measured. As the user completes their tasks, they can interact in a virtual environment by moving, holding and dropping objects.
1. The user uses the simulation sequentially, starting with the first scenario.
1. The user can move around in the factory area.
1. The user interacts with the objects while accepting the tasks coming to the panel and answering the questions.
1. When the user achieves or fails the given goals, they can see how many tasks remain in the scenario.
1. When the user successfully completes the first scenario, the next scenario that must be completed begins.
1. When the scenarios are over, the user completes the simulation.

## 3.3 Performance Requirements
To keep real the simulation, the simulation must work without any lag. VR applications must more simple than PC applications because VR systems need more power to perform the task. The minimum system requirements[1] of Occulus Rift 2 are:
* CPU: Intel i5-4590 / AMD Ryzen 5 1500X or greater
* RAM: 8 GB
* Operating System: Windows 10
* VIDEO CARD: NVIDIA GeForce GTX 970 / AMD Radeon 400 Series or better
* PIXEL SHADER: 5.1
* VERTEX SHADER: 5.1
* DEDICATED VIDEO RAM: 3 GB
## 3.4 Software System Attributes
### 3.4.1 Portability
M-Risk is created by applying Unity 3D to integrate Oculus Quest 2 virtual reality glasses.Unity3D supports many virtual reality glasses, so the system can be used with VR glasses such as  Samsung Gear VR, HTC Vive, etc. by making adjustments in the system.
### 3.4.2 Performance
With the training mode, the initial training we give to the user to understand the system should be completed in approximately seven minutes. As the user starts to see the objects in the designed environment, the details of the object are given. The object should not be rendered until the user sees it.
### 3.4.3 Usability
It is foreseen to be used for employees to be taken in system risk management training, it has a simple interface that can be understood by everyone. There is a training mode so that the employees can detect the system before testing, with this mode they are accustomed to the virtual reality system.
### 3.4.4 Availability
The system is open to the users determined by the admin, and the admin's permission is used.
### 3.4.5 Scalability
The system can be used with only one user, so there is no scalability requirement.
### 3.4.6 Security
The system is not used except for factory employees. Performance reports of employees and users who have used the program can only view the admin profile. The admin can make changes about the participants and their information.

## 3.5 Safety Requirements
The program will be used in VR devices. For this reason, at least 2 square meters of space is required for the user to move. There should be no objects in this area. They can get caught in these obstacles and injured. They could damage the VR device. Prolonged use of the VR device can cause headaches, nausea, and some radio symptoms.

# 4.References
* [1] https://www.systemrequirementslab.com/cyri/requirements/oculus-quest-2/20359
* [2]"What is Virtual Reality?", vrs.org, 2020. [Online]. Available: https://www.vrs.org.uk/virtual-reality/what-is-virtual-reality.html. [Accessed: 04- Dec- 2020].
* [3]”Risk Management”,searchcompliance.techtarget.com,2020.[Online]Available:
* https://searchcompliance.techtarget.com/definition/risk-management#:~:text=Risk%20management%20is%20the%20process,errors%2C%20accidents%20and%20natural%20disasters.[Accessed: 04- Dec- 2020].
* [4]”Unity 3D”,en.wikipedia.org/wiki/Unity_(game_engine),2020[Online].Available:
* https://en.wikipedia.org/wiki/Unity_(game_engine).[Accessed: 04- Dec- 2020].
* [5]”Virtual Reality Headset”,en.wikipedia.org/wiki/Virtual_reality_headset,2020.[Online]Available:
* https://en.wikipedia.org/wiki/Virtual_reality_headset.[Accessed: 04- Dec- 2020].
* [6]"What is Scrum?", scrum.org, 2020. [Online]. Available: https://www.scrum.org/resources/what-is-scrum. [Accessed: 04- Dec- 2020].






















