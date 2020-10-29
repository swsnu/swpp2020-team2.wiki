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

## Frontend Design
### Frontend Components
Here is frontend components, subcomponents, and services. The attributes and the methods of each component are listed in each box.
![frontend components](https://github.com/swsnu/swpp2020-team2/blob/master/doc/images/Frontend%20Components.jpg)
 
### Frontend Algorithms
#### Components
1. main
- onClickSignin(username: string, password: string) : Call backend signin api, if it is accepted, redirect to PublicCalendar page. If not, alert the user.
- onClickSignup() : Call Email api to send the user signUpLink corresponding the one’s university. 
- onClickChangePassword() : Redirect to ResetPassword page.
- onClickGuestSignI() : Redirect to GuestSignIn page.
 
2. ResetPassword
- onClickConfirm() : Change a password. 
 
3. GuestSignIn
- onClickConfirm()
 
4. Signup
-onClickConfirm()
-onClickTerms()
 
4. MyPage
-onClickSetting()
 
5. PersonalSettingProfile
-onClickUploadImage()
-onClickConfirm()
-onClickBack()
 
6. PersonalSettingPassword
-onClickConfirm()
-onClickBack()
 
7. PersonalSettingPreference
-onClickConfirm()
-onClickBack()
 
8.PublicCalendar
-onClickCreateEvent()
 
9.PrivateCalendar
 
10.EventDetail
-onClickEditEvent()
-onClickBringEvent()
-onClickLikeEvent
-onClickReportEvent
-onClickDeleteEvent
-onClickBack()
 
11.CreateEvent
-onClickUploadImage
-onClickCreateEvent
-onClickBack()
 
12. EditEvent
-onClickUploadImage
-onClickEditEvent
-onClickBack()
 
13. GroupHome
-onClickSearch
-onClickCreateGroup
 
14. SearchGroup
-onClickSearch
 
15.CreateGroup
-onClickUploadImage
-onClickCreateGroup
 
16. GroupDetail
- onClickLikeGroup
- onClickNoticeGroup
- onClickJoinGroup
- onClickReportGroup
- onClickGroupSetting
 
17. GroupSettingProfile
- onClickUploadImage
- onClickConfirm
- onClickBack
 
18.GroupSettingMembers
- onClickConfirm
- onClickBack
 
19. GroupSettingPrivacy
- onClickConfirm
- onClickBack
 
20. About
21. Privacy
22. Terms
 
 
#### Subcomponents
1. BottomBar
- onClickAbout()
- onClickPrivacy()
- onClickTerms()
 
2. TopBar
-onClickPublic()
-onClickPrivate()
-onClickGroup()
-onClickMyPage()
-onClickSignOut()
 
3. Notification
-onClickCheck()
 
4. ColorButton
-onClickColorButton()
 
5. CalendarView
--onClickPrevMonth()
-onClickNextMonth()
 
6. ListView
 
7. CalendarSideBar
 
8. Event
- onClickBringEvent()
- onClickLikeEvent()
- onClickReportEvent()
- onClickEventDetail()
 
9. Group
- onClickLikeGroup()
- onClickNoticeGroup()
- onClickJoinGroup()
- onClickReportGroup()
- onClickGroupDetail()
 
10. PersonalSettingSidebar
- onClickProfile()
- onClickChangePassword()
- onClickPreference()
 
11. GroupSettingSidebar
- onClickProfile()
- onClickMembers()
- onClickPrivacy()
 
12. ReportEvent
- onClickReportEvent()
 
13. ReportGroup
- onClickReportGroup()

### Frontend Relations
Here are the relations between components.
![frontend components relations](https://github.com/swsnu/swpp2020-team2/blob/master/doc/images/Frontend%20Component%20Diagram.jpg) 

Here are the relations between services and components.
![frontend components & services relations](https://github.com/swsnu/swpp2020-team2/blob/master/doc/images/Frontend%20Service%20Component%20Diagram.vpd.jpg)

#### Service
1. UserService
- signUp
- signIn
- signOut
- getUserById
- changePassword
- changeProfileImage
- changeName
- changeDepartment
- changeLanguage
- changeBackgroundColor
 
2. EventService
- getEventById
- getEventByDay
- createEvent
- editEvent
- deleteEvent
 
3. GroupService
- getGroupById
- createGroup
- changeName
- changeDescription
- changeImage
- changeMembers
- changePrivacy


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


## Implementation Plan
In our service, the key feature is writing and posting events in the public calendar. To implement this, the group feature must be implemented in advance since the event host is a member of a group. Due to priority, tasks on the same page, such as sorting and filtering in the public calendar, are separately assigned to sprints. Tasks in sprints are assigned in order to remove dependencies.  
      
Every feature needed for writing and posting events in the public calendar are assigned to sprint 3. After accomplishing sprint 3, the user could create a group and manage group members. Also, the user could write an event as the host. At this point, models and api in the backend are almost implemented except the filtering, sorting, and recommendation system.    
    
Several features for user’s convenience are assigned to sprint 4. Like, bring, and getting notification features enable users to express interests in events and groups. Then, the private calendar displays the user’s customized calendar. Since there are a few tasks in the backend, we will mainly focus on the frontend.    
    
The remaining features are assigned to sprint 5. They contain the challenging features such as filtering, sorting, and recommendation system. Also, report, about, privacy, terms are additional features for completeness of our service.     
    
The concentration of frontend and backend in each sprint differs, and our members will develop both frontend and backend.

| **Page** | **Feature** | **Difficulties** | **Time (hours)** | **Sprints** | **Person** | **Challenge** |
| ---------- | ---------- | ---------- | ---------- | ---------- | ---------- | ---------- |
|Sign in/up|Sign up|2|1|3||Sign up via email link|
||Sign in with id and password|1|0.5|3|||
||Sign in as a guest|1|0.5|3|||
||Change password when forgotten|1|0.5|3||Send temporary password to email|
|My Page|Click profile menu, my page button and go to my page|1|0.5|4|||
||Modify profile|1|0.5|4|||
||Change password|1|0.5|4|||
||Change preferences|1|0.5|4|||
|Public calendar|Go to public calendar and change view (calendar view/ list view)|2|3|3|||
||Change month in calendar view|1|1|3|||
||Filtering|4|1d|5||Filter with chosen options|
||Sorting|5|7d|5||AI recommendation|
||View modal window of specific date|3|2|3|||
|Details|View event details|2|1|3|||
||Post new event|3|2|3|||
||Edit event|3|2|3|||
||Like/unlike event|1|0.5|4|||
||Bring/unbring event|2|1|4|||
|Private Calendar|Go to public calendar and change view (calendar view/ list view)|2|3|4|||
||Change month in calendar view|1|1|4|||
||Filtering|4|1d|5||Filter with chosen options|
||Sorting|5|7d|5||AI recommendation|
|Group Search|Go to group search page and view my groups|2|3|3|||
||View liked groups, and recommended groups|5|3d|5||Categorize groups and sort by likes, recommendation|
||Search groups|4|3|5||Search with keywords|
|Group Details|Go to group details page and view group details|2|1|3|||
||Join group|2|1|3|||
||Like/Unlike group|1|0.5|4|||
||Get/Unget notification|3|3|4||Send notification of posted event to notified users|
|Create Group|Create new group|2|1|3|||
|Group Setting|Modify profile|1|0.5|3|||
||Manage members|1|2|3|||
||Change privacy|1|0.5|4|||
|Report|Report event/group|2|1|5|||
|About|View “about”|1|0.5|5|||
|Privacy|View “privacy”|1|0.5|5|||
|Terms|View “terms”|1|0.5|5|||

## **Testing Plan**<br />

## **Registering Issues**<br />

