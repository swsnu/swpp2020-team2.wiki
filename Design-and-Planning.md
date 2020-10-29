# Almanac
Design and Planning Document

2020/10/27 version 1.0

## Document Revision History

> Rev. 1.0 2020-10-27 - initial version

## System Architecture
![Design Details](https://github.com/swsnu/swpp2020-team2/blob/master/doc/images/Slide2.JPG)
Almanac uses **React** as frontend, **Django** as backend, and **MySQL** as database. **nginx** and **gUnicorn** are used as a web server and a web server gateway interface, respectively. Almanac uses **SendGrid** to send emails to users who wants to sign up or change passwords.
![Design Details](https://github.com/swsnu/swpp2020-team2/blob/master/doc/images/Slide3.JPG)

## Design Details
### Model:
![E-R diagram](https://github.com/swsnu/swpp2020-team2/blob/master/doc/images/Slide1.JPG)
The above diagram is the E-R diagram of models in Almanac. In each table, connected to the model's name, there are three columns. First column shows the fields (with <u>underlines</u> for primary keys), second column shows the example values, and third column shows the type of the field (with **bold** if the value should be neither null nor blank)

### View:
* **1** Sign in/up
  * **1.1** Home Page
  * **1.2** Reset Password Page
  * **1.3** Sign in as Guest Page
  * **1.4** Sign up Page
* **2** My
  * **2.1** My Page
  * **2.2** My Profile Page
  * **2.3** My Change password Page
  * **2.4** My Preference Page
* **3** Public Calendar
  * **3.1** Public Calendar Calendar View Page
  * **3.1.1** Day Modal Window
  * **3.2** Public Calendar List View Page
* **4** Details
  * **4.1** Details Page
  * **4.2** Details Modify Page
  * **4.3** Details Create Page
* **5** Private Calendar
  * **5.1** Private Calendar Calendar View Page
  * **5.2** Private Calendar List View Page
* **6** Group Search
  * **6.1** Group Search Page
* **7** Group Details
  * **7.1** Group Details Page
* **8** Create Group
  * **8.1** Create Group Page
* **9** Create Setting
  * **9.1** Group Setting Modify Profile Page
  * **9.2** Group Setting Manage Members Page
  * **9.3** Group Setting Privacy Page
* **10** Report
  * **10.1.1** Report Modal Window
* **11** About
  * **11.1** About Page
* **12** Privacy
  * **12.1** Privacy Page
* **13** Terms
  * **13.1** Terms Page

**Instructions**<br />
This is a design and planning document template for SWPP. Please fill out this template carefully.  

This will be a living document. For the first sprint you will fill in the document with the design details as you can see them before the first sprint. In subsequent sprints you will expand this document.

You have to use Github wiki for this document.

**Submission**<br />
You must send an email to swpp-staff@spl.snu.ac.kr with a PDF version of your document by the deadline.

You must send the email by the deadline in the class calendar. This is a HARD deadline.

**Document Revision History**<br />
Your first version of this document is version 1.0. After that minor changes increment the minor version number (e.g., 1.1, 1.2, …) and major changes increment the major version number and set the minor number to zero (e.g., 2.0, 3.0, …). We will follow this convention with other documents as well.

            Rev. 1.0 YYYY-MM-DD - initial version

**System Architecture**<br />
Here you should describe the **high-level architecture** of your system: the major pieces and how they fit together. Use graphical notations as much as possible in preference to English sentences. For example, you could describe the architecture using UML, if your system lends itself to these descriptions. Try to use standard architectural elements (e.g., pipe-and-filter, client-server, event-based, model-view-controller). Make sure to describe the major interfaces between components, which you will describe in more detail in the "Design details" section below.

**Design Details**<br />

## Backend Design
### API

| **Model** | **API** | **GET** | **POST** | **PUT** | **DELETE** | 
| ---------- | ---------- | ---------- | ---------- | ---------- | ---------- |
|User|/signup|X|Create new user|X|X|
||/signin|X|Log in|X|X|
||/signout|Log out|X|X|X|
||/user/:id|Get specific user|X|X|X|
||/user/:id/like_event/:eventid|X|X|Like/Unlike specific event|X|
||/user/:id/bring_event/:eventid|X|X|Bring/Unbring specific event|X|
||/user/:id/like_group/:groupid|X|X|Like/Unlike specific group|X|
||/user/:id/get_notification/:groupid|X|X|Get/Unget notification of specific group|X|
||/user/:id/join/:groupid|X|X|Join/Unjoin specific group|X|
|Event|/event/upload|X|Upload new event|X|X|
||/event/:id|Get specific event|X|Edit specific event|X|
||/event/date|Get event list by date|X|X|X|
||/event/group|Get event list by group|X|X|Delete all events of specific group|
||/event/category|Get event list by category|X|X|X|
||/event/tag|Get event list by tag|X|X|X|
||/event|Get list of all events|X|X|X|
|Category|/category|X|Create new category|X|X|
||/category/name|Get specific category by name|X|X|X|
||/category/:id|Get specific category|X|X|Delete specific category|
|Tag|/tag|X|Create new tag|X|X|
||/tag/name|Get specific tag by name|X|X|X|
||/tag:id|Get specific tag|X|X|Delete specific tag|
|Department|/department|X|Create new department|X|
||/department/name|Get department by name|X|X|X|
||/department/:id|Get specific department|X|X|Delete specific department|
|University|/university|X|Create new university|X|X|
||/university/:id|Get specific university|X|X|Delete specific university|
||/university/:name|Get university by name|X|X|X|
|Image|/image|X|Create new image|X|X|
||/image/:id|Get specific image|X|X|Delete specific image|
|Group|/group|Get list of all groups|X|X|X|
||/group/create|X|Create new group|X|X|
||/group/:id|Get specific group|X|X|Delete specific group|
|Event_report|/event_report|Get list of all event reports|Create new event report|X|X|
||/event_report/:id|Get specific event report|X|X|Delete specific event report|
||/event_report/event/:id|Get list of event reports by event|X|X|X|
|Group_report|/group_report|Get list of all group reports|Create new group report|X|X|
||/group_report/:id|Get specific group report|X|X|Delete specific group report|
||/group_report/group/:id|Get list of group reports by group|X|X|X|
|Image|/image|X|Create new image|X|X|
||/image/:id|Get specific image|X|X|Delete specific image|

### Model

| **Model** | **Field name** | **Type** |
| ---------- | ---------- | ---------- |
|User|username|Char Field(max_length = 20)|
||first_name|Text Field|
||last_name|Text Field|
||password|Char Field(max_length = 20)|
||email|Text Field|
||university|Foreign Key(University)|
||department|Foreign Key(Department)|
||profile|Foreign Key(Image)|
||likes|ManyToMany Field(Event)|
||brings|ManyToMany Field(Event)|
||gets_notification|ManyToMany Field(Group)|
|Event|title|Char Field(max_length = 64)|
||category|Foreign Key(Category)|
||group|Foreign Key(Group)|
||place|Text Field|
||date|Date Field|
||begin_time|Time Field|
||end_time|Time Field|
||content|Text Field|
||image|Foreign Key(Image)|
||count_liked|Integer Field|
||count_brought|Integer Field|
|Category|name|Char Field(max_length = 20)|
|Tag|name|Char Field(max_length = 20)|
|Group|name|Char Field(max_length = 20)|
||member|ManyToMany Field(User)|
||admin|ManyToMany Field(User)|
||king|ManyToMany Field(User)|
||description|Text Field|
||count_liked|Integer Field|
||count_notification|Integer Field|
||profile|Foreign Key(Image)|
||privacy|Integer Field|
|Event_Report|event|Foreign Key(Event)|
||reporter|Foreign Key(User)|
||content|Text Field|
|Group_Report|group|Foreign Key(Group)|
||reporter|Foreign Key(User)|
||content|Text Field|
|Department|name|Char Field(max_length = 20)|
|University|name|Char Field(max_length = 20)|
|Image|image|Image Field|


**Implementation Plan**<br />
Break down each user story described in your requirements document into programming tasks. Determine the difficulty of each task, and try to estimate the number of developer-days that the tasks should take. Try to also determine dependencies among tasks. Then, you should list all of the tasks to be done in the current sprint, a preliminary assignment of tasks to people in the group, estimates of the time for each task, dependencies between tasks, and a preliminary division into sprints (e.g., which features are implemented in the first sprint, second sprint, and so on). The plan should be designed to get some prototype system running as quickly as possible and then growing towards to the full project over a sequence of sprints. Please pay extra attention to the dependency relationships between tasks; you will almost certainly run into the situation where one bit isn't done but everything else is waiting for it. In that case, you want to know exactly where resources need to go, and how urgent each bit is (hint: NOT proportional to its size or importance in the whole system).

Try to identify the major risks for the project in general and the plan in particular. Explain what the risks are and discuss how you plan to mitigate them.

**Testing Plan**<br />
In this section goes a brief description of how you plan to test the system. Thought should be given to how mostly automatic testing can be carried out, so as to maximize the limited number of human hours you will have for testing your system. The effort you put early on on automated testing will pay off when you have to ensure that you are not breaking existing functionality in future sprints.
Consider the following kinds of testing:

- **Unit testing**: explain for what modules you plan to write unit tests, and what framework you plan to use.<br />
- **Functional testing**: What APIs you plan to test? How will you test them? What tools you will use? Will you write mocks?<br />
- **Acceptance & integration testing**: how do you plan to test the user interface and scenarios?<br />

**Registering Issues**<br />
You have to register Github issues regarding tasks for design, implementation, and testing and mark them with milestones.

**Design and planning document grading guidelines**<br />
These are the grading guidelines that staff will use to evaluate your document.

| Max points  | Design |
|-------------|--------|
| 8 | Are all parts of the document in agreement with the product requirements? |
| 10 | Is the architecture of the system described, with the major components and their interfaces? |
| 10 | Are all the external interfaces to the system specified in detail? |
| 10 | Are the major internal interfaces (e.g., client-server) specified in detail? |
| 8 | Is there sufficient detail in the design to start Iteration 1? |
| 4 | Is there reasonable detail in the design for features in future iterations? |
| | **Planning** |
| 8 | Is the plan for Iteration 1 sufficiently complete to start the implementation ? |
| 4 | Are the subteams identified and has enough thought been given to parallelization of effort and team dependencies? |
| 4 | Is there a discussion of the risks associated with this plan?  |
| 4 | Are the testing activities scheduled at the appropriate times? |
| | **Testing** |
| 5 | Does the design take into account testability of the various units, components, and subsystems ? |
| 4 | Is there a discussion of how unit testing will be done? |
| 6 | Is there a discussion of how functional (API) testing will be done automatically? |
| 4 | Is there a discussion of how acceptance/integration testing will be done? |
| | **Clarity** |
| 4 | Is the solution at a fairly consistent and appropriate level of detail? |
| 4 | Is the solution clear enough to be turned over to an independent group for implementation and still be understood? |
| 5 | Is the document making good use of semi-formal notation (UML, diagrams, etc) |
| 4 | Is the document identifying common architectural or design patterns, where appropriate? |
| 4 | Is the document carefully written, without typos and grammatical errors? | 