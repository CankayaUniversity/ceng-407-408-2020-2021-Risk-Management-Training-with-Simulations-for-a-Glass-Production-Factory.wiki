* [1. Introduction](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Risk-Management-Training-with-Simulations-for-a-Glass-Production-Factory/wiki/Software-Design-Description-(SDD)#1-introduction)
> * [1.1 Purpose](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Risk-Management-Training-with-Simulations-for-a-Glass-Production-Factory/wiki/Software-Design-Description-(SDD)#11-purpose)
> * [1.2 Scope](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Risk-Management-Training-with-Simulations-for-a-Glass-Production-Factory/wiki/Software-Design-Description-(SDD)#12-scope)
> * [1.3 Glossary](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Risk-Management-Training-with-Simulations-for-a-Glass-Production-Factory/wiki/Software-Design-Description-(SDD)#13-glossary)
> * [1.4 Overview of Document](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Risk-Management-Training-with-Simulations-for-a-Glass-Production-Factory/wiki/Software-Design-Description-(SDD)#14-overview-of-document)
> * [1.5 Motivation](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Risk-Management-Training-with-Simulations-for-a-Glass-Production-Factory/wiki/Software-Design-Description-(SDD)#15-motivation)
* [2. Architecture Design](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Risk-Management-Training-with-Simulations-for-a-Glass-Production-Factory/wiki/Software-Design-Description-(SDD)#2-architecture-design)
> * [2.1 Simulation Design Approach](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Risk-Management-Training-with-Simulations-for-a-Glass-Production-Factory/wiki/Software-Design-Description-(SDD)#21-simulation-design-approach)
> > * [2.1.1 Class Diagram](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Risk-Management-Training-with-Simulations-for-a-Glass-Production-Factory/wiki/Software-Design-Description-(SDD)#211-class-diagram)
> * [2. 2 Architecture Design of Simulation](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Risk-Management-Training-with-Simulations-for-a-Glass-Production-Factory/wiki/Software-Design-Description-(SDD)#22-architecture-design-of-simulation)
> > * [2.2.1 Profile Management](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Risk-Management-Training-with-Simulations-for-a-Glass-Production-Factory/wiki/Software-Design-Description-(SDD)#221-profile-management)
> > * [2.2.2 Training Mode](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Risk-Management-Training-with-Simulations-for-a-Glass-Production-Factory/wiki/Software-Design-Description-(SDD)#222-training-mode)
> > * [2.2.3 Scenario Mode](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Risk-Management-Training-with-Simulations-for-a-Glass-Production-Factory/wiki/Software-Design-Description-(SDD)#223-scenario-mode)
>  * [2.3 Activity Diagram](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Risk-Management-Training-with-Simulations-for-a-Glass-Production-Factory/wiki/Software-Design-Description-(SDD)#23-activity-diagram)
* [3. Use Case Realization](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Risk-Management-Training-with-Simulations-for-a-Glass-Production-Factory/wiki/Software-Design-Description-(SDD)#3-use-case-realization)
> * [3.1 Brief Description](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Risk-Management-Training-with-Simulations-for-a-Glass-Production-Factory/wiki/Software-Design-Description-(SDD)#31-brief-description)
> > * [3.1.1 GUI](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Risk-Management-Training-with-Simulations-for-a-Glass-Production-Factory/wiki/Software-Design-Description-(SDD)#311-gui)
> > * [3.1.2 Environment](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Risk-Management-Training-with-Simulations-for-a-Glass-Production-Factory/wiki/Software-Design-Description-(SDD)#312-environment)
> > * [3.1.3 Sound Editing](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Risk-Management-Training-with-Simulations-for-a-Glass-Production-Factory/wiki/Software-Design-Description-(SDD)#313-sound-editing)
> > * [3.1.4 Quiz Design](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Risk-Management-Training-with-Simulations-for-a-Glass-Production-Factory/wiki/Software-Design-Description-(SDD)#314-quiz-design)
> > * [3.1.5 Character Design](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Risk-Management-Training-with-Simulations-for-a-Glass-Production-Factory/wiki/Software-Design-Description-(SDD)#315-character-design)
* [4. Environment](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Risk-Management-Training-with-Simulations-for-a-Glass-Production-Factory/wiki/Software-Design-Description-(SDD)#4environment)
* [5 References](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Risk-Management-Training-with-Simulations-for-a-Glass-Production-Factory/wiki/Software-Design-Description-(SDD)#5references)

***

# 1. INTRODUCTION
## 1.1. Purpose				
The purpose of this Software Design Document is to provide details of the titled project as “Mrisk Management”. The target audience of this project is glass production factories. It aims to teach the correct behavior in case of accidents that may occur in the glass factory. It is aimed to create an environment containing real world objects. This program consists of two main modes as training and scenario mode. In the training mode, the participants tour the factory area. Information about the risks will be given. After the information, a participatory test will be done. If the result of the test is not above a certain score, it can switch to scenario mode. In scenario mode, participants will start in the factory area. It will be directed to the task area in the factory with red arrows. Risk environments will be created for the participant. A certain time will be given to respond to this risk. It is designed to be used in VR technology of simulation. An area of ​​2 square meters should be created for the participant to move freely.

## 1.2. Scope				
This SDD document is the description of the design of project M-risk Management. This project has been developed using Unity3D game engine. Unity3D allows the developers a great interface [1]. Unity3D has support to build an application for Android, Apple, Windows and other popular platforms. Also, Unitys' physic effects get help to that realism and these effects will be used in the M-Risk project too. Besides, Unity supports C# programming language and moreover, Unity has private usable functions developed as libraries in C# language. Unity3D has also JavaScript support too but M-Risk Project will developed with using C# language. In addition to the programming language, the GameObject and component system enables us to define complex hierarchical tasks [2].

In the general perspective, simulation designed for improving employees' risk management ability. Characters can move freely in the designed Factory environment. In the training part, the user will get a chance to know what simulation can do. This mode can be thought of as a first look of the simulation. There is a simple factory environment and users get familiar to the environment while moving around. Also there is an integrated mode in the Training mode. Thanks to that integrated mode, users face the main directives like move to the point or answer the question using Oculus Quest2. Thanks to that promotion mode, whether an individual is ready to pass scenario mode or not can be tested. The second mode is called scenario mode. This mode is the main part of simulation. Employees came across the specified risks in this mode. Risk occurs and some professionally prepared questions are asked to employees. This question's main purpose is to teach the acts against the risk situations and also to test the employees knowledge.

## 1.3. Glossary	
![](https://user-images.githubusercontent.com/68256356/103142592-a8b1a880-4716-11eb-9122-568840b39d75.PNG)

## 1.4. Overview of Document		
SDD is subdivided with numbers and the contents of the sections are mentioned below.
Section 2 is the architectural design part that explains the diagrams that make up the system and architectural design of the project phases, shows the design elements, explains the diagrams that create the exceptions and conditions of the system.
With the 3rd section, the schemes of the use cases and the contents of the schemes in the SRS document are transferred.
Section 4 explains the environmental design of the scenarios, the construction stages of this design, how the objects are created while they are used in environmental design, and the technical parts of how they are distributed.
Section 5 is the references that are used in the document.

## 1.5. Motivation				
In today's world where a new technology is developed every day, we are senior computer engineering students who follow new technologies with curiosity.Virtual reality technology is developing at an ever-accelerating pace and we have observed that it can be used in many areas. The most commonly used tools are virtual reality glasses. With virtual reality glasses, you can look any way you want in a real world-like environment designed in 3D and navigate as you wish.While developing our project, we used the game engine Unity 3D, the interface of which we are familiar with. 3D graphics and its compatibility with all different platforms and devices have been effective in choosing Unity 3D, which is among the most popular game engines.We used Oculus Quest, a virtual reality headset, to develop our project in a virtual reality environment. We did research on integration and read the documents.As a result of the research we conducted on risk management, we realized that risk management education is only with theoretical knowledge, without being translated into practical training in institutions and companies. We have decided to combine these two areas so that the training can be applied in simulations developed with virtual reality technology so that the training can be a factor that prevents productivity in such places.

# 2. Architecture Design
## 2.1. Simulation Design Approach
It was planned to use the Scrum method to develop projects. This method is an agile software development method. The Scrum model progresses through a series of project sprints. Each sprint should last a maximum of 30 days. The repetition length for each sprint should be equal. Each sprint contains missions with their own different points and risk points. The development team should hold meetings of a maximum of 15 minutes each day. 
There are 3 main roles in the Scrum method. These are the product owner, the scrum master and the writing team. The product owner is the person who maintains the communication between the software team and the business unit. Scrum Master knows scrum rules and theories well. 

It is the person responsible for the team's implementation of these rules. The software team is the person who will complete all the work involved in a sprint. The Scrum method ensures that the problem is solved before it grows. Managing changes is easier with the use of sprint and continuous notification [3]. Below is the Gantt chart. Task and time boxes define the work done and indicate its duration.

![](https://user-images.githubusercontent.com/68256356/103142342-97ff3380-4712-11eb-9f0d-70b11ac46eb3.PNG)
![Adsız](https://user-images.githubusercontent.com/72972424/114239681-0a78e400-998f-11eb-849d-e06ae873e75f.jpg)


### 2.1.1 Class Diagram 

![](https://user-images.githubusercontent.com/68256356/103142348-bcf3a680-4712-11eb-9810-3584949378f9.PNG)

Figure 2 displays the information about the connections between system attributes. The main player has located the middle of the class diagram. The employee is the player of Scenario and Training mode. Every employee reaches the simulation modes with self ID and name. In the training mode, there is an Orientation Mode which guides the player about simulation. Employees can enter the Orientation Mode or just practice freely. This practice mode educates the Employee for Scenario Mode. In the scenario mode, the Employee can show the self-performance and current scenario number. Because there is more than one scenario. In the general perspective, An admin will manage all processes. Admin will allow the employee to use the system and admin can learn the employees’ performances. On the report page, the admin can see all employees and their learning process. Generally, a system done for employees and admin will evaluate the employees’ performance. 

## 2.2. Architecture Design of Simulation	
### 2.2.1 Profile Management

**Summary:** This system is available for both standard users and users in administrative positions.Users can use training and scenario mode and log out of the system. Admin user can register and unregister a user, update people's information. Allows the user to use mods.

**Actor:** Admin, Employee

**Precondition:** The employee must have received theoretical training in risk management and must be registered in the system.

**Basic Sequence:**
1. Admin allows the user to begin.
2. Admin logs the user into the system.
3. Admin can view users' records and update.
4. The employee starts training starting from the training mode.
5. The employee can exit training.

**Post Condition:** There is no post condition.

**Priority:** Medium

### 2.2.2 Training Mode				

**Summary:** This system can be used by both workers and admin. Employees can visit the factory, receive training, take exams, and answer questions. Manager can add, update and delete questions.

**Actor:** Admin, Employee

**Prerequisite:** The manager must assign this task to the employee.

**Basic Sequence:**
1.  Admin assigns employee tasks.
2.  The employee navigates in the factory environment.
3.  The video gives training about the risks.
4.  The employee will take a quiz.
5.  If the result of the test fails, it will be retained.
6.  The manager can add ,remove and update questions

**Exception:** There is no exception.

**Posting Change:** Admins’ changes will be recorded in the relevant table. The employee’s score will be updated in the relevant table.

**Priority:** Medium

### 2.2.3 Scenario Mode				
**Summary:** The manager gives permission to employees to use simulation mode. Scenario mode includes 3 different risk management scenarios. Switching from one mode to another will not be allowed without completing it. At the end a performance report will be displayed to the employee.

**Actor:** Admin, Employee

**Prerequisite:** Training mode must be completed by the employee before starting the scenario mode and permission must have taken from the manager.

**Basic Sequence:**
1. Employees can pause the scenario mode.
2. Employees can move around the factory environment.
3. Employees can interact with the objects.
4. During the production process risk events occur. 
5. The employee is asked questions about solve the risk problem
6. If answers can solve the problem, the employee goes to the next scenario.

**Exception:** There is no exception.

**Posting Change:** None

**Priority:** High


## 2.3. Activity Diagram
![](https://user-images.githubusercontent.com/68256356/103142361-f0363580-4712-11eb-902f-03de4ad8e6a7.PNG)
	
Figure 3 is an activity diagram explaining how the system works.The user that admin saves on the system then allows it starts with training mode.With this mode, you are taught how to use the system by navigating around, then sample questions such as test questions that exist in scenario mode are directed to prepare the scenario mode.After successfully completing this part, it is directed to scenario mode. After successfully completing the stages in scenario mode, the training is completed. The user can exit at any point. After the training is completed, the admin can view the records.
# 3. Use Case Realization 	
![](https://user-images.githubusercontent.com/68256356/103142369-0fcd5e00-4713-11eb-897f-7ee258411b73.PNG)
## 3.1 Brief Description
The Components of Simulation Based on Virtual Reality are shown above.Block diagrams of the designed systems are shown. The system has 5 main components. These components have submodels.

### 3.1.1 GUI
GUI module is the general design of the system.Manages and directs employees’ interactions. These are Main Menu,Pause Menu,Options,Progress Bar. The main menu is the start page. Manager login or logout. Options show options within the simulation.The progress bar shows the employee’s progress.

### 3.1.2 Environment				             
Environment is separated into two modes as a scenario and a training. Fundamentally, both modes use the same factory environment. But there are more machines and other environmental assets in the factory. Because, users are expected to move freely in the training environment and a more simple environment allows that.

### 3.1.3 Sound Editing  
Sounds are used to provide the user a more realistic factory environment. These sounds are generally factory machine noise. These sounds are attached to machines. It means when users go far away from the sound source, sound loud will decrease. In addition, when there is a movement or risks are occurred some effect sounds will be used in order to attract attention to specific places. 
### 3.1.4 Quiz Design	
The quiz is questions that ask what to do against the risk. Employees face these questions after risk occurred. If risk managed true, the user is deemed to have overcome the problem and qualify for the next scenario. Risk questions will be prepared with the managers of GrupCam and SONO software company. Occurred risks and taken actions will be taken directly in real life examples.  
				
### 3.1.5 Character Design
In the simulation, character can move freely in the factory environment and can choose the asked actions against risks by using Oculus Quest2 joysticks.


		
# 4.Environment

In our project, a virtual environment was created with 3D modeling by adhering to a factory sample.While the factory environment is being made, the designs of the objects that exist in real life are made in three dimensions in the modeling programs, then we transfer these objects to the unity project where we organize the terrain.We have only one area for our education.The user, the character in the simulation, starts training mode inside the factory. In this mode, he wanders around the factory, recognizes the tools and environment in the factory. The user discovers to click on the yes and no buttons on the screen by giving a few test screens.After this mode, with the scenario mode, events consisting of 3 parts take place within the factory where the user will receive risk management training and questions are asked on the test screens, tasks are given to learn what to do in these events. Task points are marked with flashing lights, reaching those areas and reaching the quiz screens.The success of the tests that the user has completed is measured, and accordingly, it is decided whether the training has been completed or not. The duration of these tests is followed up.
	
# 5.References
1. "Unity - Products", Unity, 2017. [Online]. Available: https://unity3d.com/unity. [Accessed: 23- Dec- 2020]
2. Juliani, A., Berges, V. P., Vckay, E., Gao, Y., Henry, H., Mattar, M., & Lange, D. (2018). Unity: A general platform for intelligent agents. arXiv preprint arXiv:1809.02627.
3. All You Need to Know About UML Diagrams: Types and 5+ Examples. (2018). Retrieved 25 December 2020, from https://tallyfy.com/uml-diagram/
4. What is Virtual Reality? - Virtual Reality Society. (2020). Retrieved 22 December 2020, from https://www.vrs.org.uk/virtual-reality/what-is-virtual-reality.html
5. Software design description. (2014). Retrieved 23 December 2020, from https://en.wikipedia.org/wiki/Software_design_description
6. What is Scrum?. (2020). Retrieved 25 December 2020, from https://www.scrum.org/resources/what-is-scrum
7. What is Risk Management and Why is it Important?. (2020). Retrieved 25 December 2020, from https://searchcompliance.techtarget.com/definition/risk-management#:~:text=Risk%20managem

	
