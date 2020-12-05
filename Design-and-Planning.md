# Almanac
Design and Planning Document

2020/11/14 version 1.1

## Document Revision History

> Rev. 1.0 2020-10-31 - initial version

> Rev. 1.1 2020-11-14 - sprint 3 version

> Rev. 1.2 2020-11-28 - sprint 4 version

> Rev. 1.3 2020-12-11 - sprint 5 version

## System Architecture
![Design Details](https://github.com/swsnu/swpp2020-team2/blob/master/doc/images/Slide2.JPG)
Almanac uses **React** as frontend, **Django** as backend, and **MySQL** as database. **nginx** and **gUnicorn** are used as a web server and a web server gateway interface, respectively. Almanac uses **SendGrid** to send emails to users who wants to sign up or change passwords.
![Design Details](https://github.com/swsnu/swpp2020-team2/blob/master/doc/images/Slide3.JPG)

## Design Details
### Model:
![E-R diagram](https://github.com/swsnu/swpp2020-team2/blob/master/doc/images/Slide1.JPG)
The above diagram is the E-R diagram of models in Almanac. In each table, connected to the model's name, there are three columns. First column shows the fields (with <u>underlines</u> for primary keys), second column shows the example values, and third column shows the type of the field (with **bold** if the value should be neither null nor blank)

### View:
![diagram1](https://github.com/swsnu/swpp2020-team2/blob/master/doc/images/Slide4.JPG)
![diagram2](https://github.com/swsnu/swpp2020-team2/blob/master/doc/images/Slide5.JPG)
![diagram3](https://github.com/swsnu/swpp2020-team2/blob/master/doc/images/Slide6.JPG)
The above are the diagram of relations of views (pages).
* **1** Sign in/up
  * **1.1** Home Page (/home, /)
    * A user can sign in and be redirected to Public Calendar Page.
    * New user receives an email for sign up if he/she provides the valid email.
  * **1.2** Reset Password Page (/reset_password)
    * A user receives an email which has a link to Public Calendar Page if he/she provides valid ID and email.
    * After that, the user can change password (by visiting My Change password Page).
  * **1.3** Sign in as Guest Page (/guest_signin)
    * A user without email can sign in as guest, and then use the service with limitations.
  * **1.4** Sign up Page (/signup)
    * A user can sign up and be redirected to Public Calendar Page.
* **2** My
  * **2.1** My Page (/mypage)
    * A user can show his/her personal information.
  * **2.2** My Profile Page (/mypage/profile)
    * A user can renew profile image.
    * A user can modify name or department.
  * **2.3** My Change password Page (/mypage/password)
    * A user can change password.
  * **2.4** My Preference Page (/mypage/preference)
    * A user can choose preferences (language and background color).
* **3** Public Calendar
  * **3.1** Public Calendar Page (/public)
    * A user can see all posted events in Calendar View or List View.
    * A user can filter or sort events in the way he/she wants.
  * **3.1.1** Day Modal Window
    * A user can see all events of the day he/she chose, in a form of list.
* **4** Details
  * **4.1** Details Page (/details/:event_id)
    * All details of an event is shown, including title, group, category, date, time, place, content, images and tags.
  * **4.2** Details Modify Page (/details/modify/:event_id)
    * A user can modify the details of already posted event.
  * **4.3** Details Create Page (/details/create)
    * A user can create new event with his/her group, if he/she has the admin permission.
* **5** Private Calendar
  * **5.1** Private Calendar Page (/private)
    * A user can see all brought events in Calendar View or List View.
    * A user can filter or sort events in the way he/she wants.
* **6** Group Search
  * **6.1** Group Home Page (/group/home)
    * A user can see all groups in three tabs(groups he/she liked, his/her groups, other groups).
  * **6.2** Group Search Page (/group/search)
    * A user can search for groups matching with the searched string.
* **7** Group Details
  * **7.1** Group Details Page (/group/details/:group_id)
    * A user can see all details of the group.
    * The name, description, events of the groups, and members and their roles are shown.
* **8** Create Group
  * **8.1** Create Group Page (/group/create)
    * A user can create a new group and be a king of the group.
* **9** Create Setting
  * **9.1** Group Setting Modify Profile Page (/group/profile/:group_id)
    * A user can modify group name, description or profile image of the group.
  * **9.2** Group Setting Manage Members Page (/group/members/:group_id)
    * A user can accept or reject join requests.
    * A king user can give admin permissions to other member, or remove admin permissions from other member.
    * A king user can expel group members.
    * A king user can give king permission to other member.
  * **9.3** Group Setting Privacy Page (/group/privacy/:group_id)
    * A user can modify privacy setting of the group.
* **10** Report
  * **10.1.1** Report Event Modal Window
    * A user can report events with reasons.
  * **10.1.2** Report Group Modal Window
    * A user can report groups with reasons.
* **11** About
  * **11.1** About Page (/about)
    * A user can see general information about Almanac.
* **12** Privacy
  * **12.1** Privacy Page (/privacy)
    * A user can see Privacy information about Almanac.
* **13** Terms
  * **13.1** Terms Page (/terms)
    * A user can see Terms information about Almanac.

### Controller:
![Design Details](https://github.com/swsnu/swpp2020-team2/blob/master/doc/images/controller.png)

## Frontend Design
### Frontend Components
Here is frontend components, subcomponents, and services. The attributes and the methods of each component are listed in each box.
![frontend components](https://github.com/swsnu/swpp2020-team2/blob/master/doc/images/Frontend%20Components.jpg)
 
### Frontend Algorithms
#### Components
1. main
- onClickSignin(username: string, password: string) : Call backend signin api, if it is accepted, redirect to PublicCalendar page. If not, alert the user.
- onClickSignup(username: string, password: string,universityId: number, departmentId: number, firstName: string, lastName: string) : Call Email api to send the user signUpLink corresponding the one’s university. 
- onClickChangePassword() : Redirect to ResetPassword page.
- onClickGuestSigIn() : Redirect to GuestSignIn page.
 
2. ResetPassword
- onClickConfirm(userId: number, password: string) : Change a password. 
 
3. GuestSignIn
- onClickConfirm(universityId: number) : Redirect to PublicCalnedar page.
 
4. Signup
- onClickConfirm() : Redirect to Main page.
- onClickTerms() : Redirect to Terms page.
 
5. MyPage
- onClickSetting() : Redirect to PersonalSettingProfile page.
 
6. PersonalSettingProfile
- onClickUploadImage() : Call Filesystem api.
- onClickConfirm() : Save the modified information.
- onClickBack() : Redirect to MyPage page.
 
7. PersonalSettingPassword
- onClickConfirm() : Save the modified information.
- onClickBack() : Redirect to MyPage page.
 
8. PersonalSettingPreference
- onClickConfirm() : Save the modified information.
- onClickBack() : Redirect to MyPage page.
 
9. PublicCalendar
- onClickCreateEvent() : Redirect to CreateEvent page.
 
10. PrivateCalendar
 
11. EventDetail
- onClickEditEvent(userId:number, eventId: number) : Redirect to EditEvent page.
- onClickBringEvent(userId:number, eventId: number) : The selected event would be saved into PrivateCalendar. If the user already brought the event, this method will cancel it.
- onClickLikeEvent(userId:number, eventId: number) : The selected event would be an element of LikeEventList of the user who is logged in. If the user already liked the event, this method will cancel it.
- onClickReportEvent(userId:number, eventId: number) : If the user thinks the event has the problem, the user can report the event to app’s managers. Bring up ReportEvent modal window.
- onClickDeleteEvent(userId:number, eventId: number) : The event would be deleted. Redirect to previous page.
- onClickBack() : Redirect to previous page.
 
12. CreateEvent
- onClickUploadImage() : Upload the images corresponding to the new event.  Call Filesystem Api. 
- onClickCreateEvent() : The event is saved. Redirect to EventDetail page corresponding to the new event.
- onClickBack() : Redirect to PublicCalendar page.
 
13. EditEvent
- onClickUploadImage() : Upload the images corresponding to the event.  Call Filesystem Api. 
- onClickEditEvent() : The event is saved. Redirect to EventDetail page corresponding to the modified event.
- onClickBack() : Redirect to EventDetail page.
 
14. GroupHome
- onClickSearch(searchTerm: string) : Redirect to SearchGroup page with searchTerm input value.
- onClickCreateGroup(userId:number) : Redirect to CreateGroup page.
 
15. SearchGroup
- onClickSearch(searchTerm: string) : Redirect to SearchGroup page with searchTerm input value.
 
16. CreateGroup
- onClickUploadImage() : Upload the ProfileImage corresponding to a new group.  Call Filesystem Api. 
- onClickCreateGroup() : A new group is saved. Redirect to GroupDetail page corresponding to the new group.
 
17. GroupDetail
- onClickLikeGroup(userId:number, groupId: number) : The selected group would be an element of LikeGroupList of the user who is logged in. If the user already liked the group, this method will cancel it.
- onClickNoticeGroup(userId:number, groupId: number) : The selected group would be an element of NoticeGroupList of the user who is logged in. If the user already noticed the group, this method will cancel it.
- onClickJoinGroup(userId:number, groupId: number) : The logged in user sends a request to the group managers to be a member of the group.
- onClickReportGroup(userId:number, groupId: number) : If the user thinks the group has a problem, the user can report the group to app’s managers. Bring up ReportGroup modal window.
- onClickGroupSetting(userId:number, groupId: number) : Redirect to GroupSettingProfile page.
 
18. GroupSettingProfile
- onClickUploadImage() : Upload the ProfileImage corresponding to the selected group. Call Filesystem Api. 
- onClickConfirm() : Save the modified information.
- onClickBack() : Redirect to the GroupDetail. If user doesn’t click the onClickConfirm(), the information would not be changed as modified information.
 
19. GroupSettingMembers
- onClickConfirm() : Save the modified information.
- onClickBack() : Redirect to GroupDetail page.
 
20. GroupSettingPrivacy
- onClickConfirm() : Save the modified information.
- onClickBack() : Redirect to GroupDetail page.
 
21. GroupSettingDelete
- onClickConfirm() : Delete the group if input is correct.
- onClickBack() : Redirect to GroupDetail page.

22. About
23. Privacy
24. Terms
 
 
#### Subcomponents
1. BottomBar
- onClickAbout() : Redirect to About page.
- onClickPrivacy() : Redirect to Privacy page.
- onClickTerms() : Redirect to Terms page.
 
2. TopBar
- onClickPublic() : Redirect to PublicCalendar page.
- onClickPrivate() : Redirect to PrivateCalendar page.
- onClickGroup() : Redirect to GroupHome page.
- onClickMyPage() : Redirect to Mypage page.
- onClickSignOut() : Redirect to Main page with logging out.
 
3. Notification
- onClickCheck(notificationId: number) : Redirect to the Detail page corresponding to the notification.
 
4. ColorButton
- onClickColorButton() : Change the color to the selected color.
 
5. CalendarView
- onClickPrevMonth() : Change the view to the previous month.
- onClickNextMonth() : Change the view to the next month.
 
6. ListView
7. CalendarSideBar
8. Event
- onClickBringEvent(userId:number, eventId: number) : The selected event would be saved into PrivateCalendar.
- onClickLikeEvent(userId:number, eventId: number) : The selected event would be an element of LikeEventList of the user who is logged in.
- onClickReportEvent(userId:number, eventId: number) :  If user thinks the event has the problem, the user can report the event to app’s managers. Redirect to ReportEvent page. 
- onClickEventDetail() : Redirect to EventDetail page corresponding to the event.
 
9. Group
- onClickLikeGroup(userId:number, groupId: number) : The selected group would be an element of LikeGroupList of the user who is logged in.
- onClickNoticeGroup(userId:number, groupId: number) : The selected group would be an element of NoticeGroupList of the user who is logged in.
- onClickJoinGroup(userId:number, groupId: number) : The logged in user sends a request to the group managers to be a member of the group.
- onClickReportGroup(userId:number, groupId: number) : If user thinks the group has a problem, the user can report the group to app’s managers. Redirect to ReportGroup page. 
- onClickGroupDetail() : Redirect to GroupSettingProfile page.

10. GroupCalendar
- onClickEvent() : Redirect to EventDetail page of selected event.
 
11. PersonalSettingSidebar
- onClickProfile() : Redirect to PersonalSettingProfile page.
- onClickChangePassword() : Redirect to PersonalSettingPassword page.
- onClickPreference() : Redirect to PersonalSettingPreference page.
 
12. GroupSettingSidebar
- onClickProfile() : Redirect to GroupSettingProfile page.
- onClickMembers() : Redirect to GroupSettingMembers page.
- onClickPrivacy() : Redirect to GroupSettingPrivacy page.
- onClickDelete() : Redirect to GroupSettingDelete page.
 
13. ReportEvent
- onClickReportEvent() : The event title and content information are saved and sent to app’s manager. Then the modal would be quit.
 
14. ReportGroup
- onClickReportGroup() : The group title and content information are saved and sent to app’s manager. Then the modal would be quit.
 

#### Services
1. UserService
- signUp(username: string, password: string,universityId: number, departmentId: number, firstName: string, lastName: string) -> Promise<{status: boolean, reason: enum, user: object}>: Call Backend Api, and return the result.
- signIn(username: string, password: string) -> Promise<status: boolean, reason: enum, user: object>: Call Backend Api, and return the result
- signOut() : Promise<status: boolean, reason: enum, user: object>: Call Backend Api, and return the result.
- getUserById(userId: number) ->Promise<status: boolean, reason: enum, user: object>: Call Backend Api, and return the user.
- changePassword(userId: number, password: string) ->Promise<{status: boolean, reason: enum}>: Call Backend Api , and return the result.
- changeProfileImage(userId: number) ->Promise<{status: boolean, reason: enum, photoId: number}>: Call Backend Api, and return the result.
- changeName(userId: number, name: string) ->Promise<{status: boolean, reason: enum}>: Call Backend Api, and return the result.
- changeDepartment(userId: number, departmentId: number) ->Promise<{status: boolean, reason: enum}>: Call Backend Api, and return the result.
- changeLanguage(userId: number, languageId: number)  ->Promise<{status: boolean, reason: enum}>: Call Backend Api, and return the result.
- changeBackgroundColor(userId: number, colorId: number)  ->Promise<{status: boolean, reason: enum}>: Call Backend Api, and return the result.
 
2. EventService
- getEventById(eventId: number) ->Promise<status: boolean, reason: enum, event: object>: Call Backend Api, and return the event.
- getEventByDay(year: number, month: number, day: number) ->Promise<status: boolean, reason: enum, events: []>: Call Backend Api, and return the event.
- createEvent(title: string, groupId: number, date: string, categoryId: number, place: string, startTime: string, endTime: string, photos: image[], Tags: string[]) ->Promise<status: boolean, reason: enum, event: object>: Call Backend Api to create a new event, and return the result.
- editEvent(eventId: number) ->Promise<status: boolean, reason: enum, event: object>: Call Backend Api to edit the event, and return the result.
- deleteEvent(eventId: numver) -> Promise<status: boolean, reason: enum, event: object>: Call Backend Api to delete the event, and return the result.
 
3. GroupService
- getGroupById(groupId: number) -> Promise<status:boolean, reason:enum, group: object>: Call Backend Api, and return the result.
- createGroup() -> Promise<status:boolean, reason:enum, groupId: number>: Call Backend Api to create a new group, and return the result.
- changeName(groupId: number, name: string) -> Promise<status:boolean, reason:enum>: Call Backend Api to edit the event, and return the result.
- changeDescription(groupId: number, description: string) ->Promise<status:boolean, reason:enum>: Call Backend Api to edit the event, and return the result.
- changeImage(groupId: number, photo: image) ->Promise<status:boolean, reason:enum>: Call Backend Api to edit the GroupProfileImage, and return the result.
- changeMembers(groupId: number) ->Promise<status:boolean, reason:enum>: Call Backend Api to manage the group members, and return the result.
- changePrivacy(groupId: number, privacy: string) ->Promise<status:boolean, reason:enum>: Call Backend Api to edit the GroupPrivacy, and return the result.


### Frontend Relations
Here are the relations between components.
![frontend components relations](https://github.com/swsnu/swpp2020-team2/blob/master/doc/images/Frontend%20Component%20Diagram.jpg) 

Here are the relations between services and components.
![frontend components & services relations](https://github.com/swsnu/swpp2020-team2/blob/master/doc/images/Frontend%20Service%20Component%20Diagram.jpg)


## Backend Design
Here are backend design details. We use the models which we describe above (in design details).    
### API

All APIs should contain "/api" in front.

| **Model** | **API** | **GET** | **POST** | **PUT** | **DELETE** | 
| ---------- | ---------- | ---------- | ---------- | ---------- | ---------- |
|User|/signup|X|Create new user|X|X|
||Input Json||{username: 'ray017', first_name: 'Raegeon', last_name: 'Lee', password: 'password', email: 'cbda117@snu.ac.kr', university: 1, department: 1}|||
||Output Json||No Json|||
||/signup/activate/:uidb64/:token|Activate user account|X|X|X|
||Input Json|No Json||||
||Output Json|No Json||||
||/signin|X|Log in|X|X|
||Input Json||{username: 'ray017', password: 'password'}|||
||Output Json||{id: 1, username: 'ray017', first_name: 'Raegeon', last_name: 'Lee', password: 'HashedNonce', email: 'cbda117@snu.ac.kr', is_active: True, university: 1, department: 1}|||
||/signout|Log out|X|X|X|
||Input Json|No Json||||
||Output Json|No Json||||

| **Model** | **API** | **GET** | **POST** | **PUT** | **DELETE** | 
| ---------- | ---------- | ---------- | ---------- | ---------- | ---------- |
||/user/signin|Get logged in user|X|X|X|
||Input Json|No Json||||
||Output Json|{id: 1, username: 'ray017', first_name: 'Raegeon', last_name: 'Lee', password: 'HashedNonce', email: 'cbda117@snu.ac.kr', is_active: True, university: 1, department: 1}||||
||/user/signin/full|Get full info about logged in user|X|X|X|
||Input Json|No Json||||
||Output Json|{id: 1, username: 'ray017', first_name: 'Raegeon', last_name: 'Lee', password: 'HashedNonce', email: 'cbda117@snu.ac.kr', is_active: True, university: 1, department: 1, profile: 1, background: 1, language: 1, likes: [1, 2], brings: [1], join_requests:[], likes_group: [], gets_notification: [1], members: [1, 2], admins: [1], kings: [1]}||||
||/user/:user_id|Get specific user|X|X|X|
||Input Json|No Json||||
||Output Json|{id: 1, username: 'ray017', first_name: 'Raegeon', last_name: 'Lee', password: 'HashedNonce', email: 'cbda117@snu.ac.kr', is_active: True, university: 1, department: 1}||||
||/user/:user_id/full|Get full info about specific user|X|X|X|
||Input Json|No Json||||
||Output Json|{id: 1, username: 'ray017', first_name: 'Raegeon', last_name: 'Lee', password: 'HashedNonce', email: 'cbda117@snu.ac.kr', is_active: True, university: 1, department: 1, profile: 1, background: 1, language: 1, likes: [1, 2], brings: [1], join_requests:[], likes_group: [], gets_notification: [1], members: [1, 2], admins: [1], kings: [1]}||||
||/user/signin/like_event|X|X|Like/Unlike specific event|X|
||Input Json|||{event: 1, operation: 'add'}||
||Output Json|||No Json||
||/user/signin/bring_event|X|X|Bring/Unbring specific event|X|
||Input Json|||{event: 1, operation: 'add'}||
||Output Json|||No Json||
||/user/signin/like_group|X|X|Like/Unlike specific group|X|
||Input Json|||{group: 1, operation: 'remove'}||
||Output Json|||No Json||
||/user/signin/get_notification|X|X|Get/Unget notification of specific group|X|
||Input Json|||{group: 1, operation: 'add'}||
||Output Json|||No Json||
||/user/signin/join_request|X|X|Add/Delete join request to specific group|X|
||Input Json|||{group: 1, operation: 'remove'}||
||Output Json|||No Json||
||/user/signin/change_password|X|X|Change password of specific user|X|
||Input Json|||{password: 'password2'}||
||Output Json|||No Json||
||/user/signin/change_profile|X|X|Change profile of specific user|X|
||Input Json|||{profile: 1}||
||Output Json|||No Json||
||/user/signin/change_background|X|X|Change background color of specific user|X|
||Input Json|||{background: 1}||
||Output Json|||No Json||
||/user/signin/change_language|X|X|Change language of specific user|X|
||Input Json|||{language: 1}||
||Output Json|||No Json||

| **Model** | **API** | **GET** | **POST** | **PUT** | **DELETE** | 
| ---------- | ---------- | ---------- | ---------- | ---------- | ---------- |
|Category|/category|Get all categories|Create new category|X|X|
||Input Json|No Json|{name: 'performance'}|||
||Output Json|list of {id: 1, name: 'performance'}|{id: 1, name: 'performance'}|||
||/category/:category_id|Get specific category|X|X|Delete specific category|
||Input Json|No Json|||No Json|
||Output Json|{id: 1, name: 'performance'}|||No Json|
||/category/name/:name|Get specific category by name|X|X|X|
||Input Json|No Json||||
||Output Json|{id: 1, name: 'performance'}||||
|Tag|/tag|Get all tags|Create new tag|X|X|
||Input Json|No Json|{name: 'waffle'}|||
||Output Json|list of {id: 1, name: 'waffle'}|{id: 1, name: 'waffle'}|||
||/tag/:tag_id|Get specific tag|X|X|Delete specific tag|
||Input Json|No Json|||No Json|
||Output Json|{id: 1, name: 'waffle'}|||No Json|
||/tag/name/:name|Get specific tag by name|X|X|X|
||Input Json|No Json||||
||Output Json|{id: 1, name: 'waffle'}||||
||/tag/recommend|X|Get recommendation about tags|X|X|
||Input Json||{content: 'Welcome to our event.'}|||
||Output Json||list of {id: 1}|||

| **Model** | **API** | **GET** | **POST** | **PUT** | **DELETE** | 
| ---------- | ---------- | ---------- | ---------- | ---------- | ---------- |
|Department|/department|Get all departments|Create new department|X|X|
||Input Json|No Json|{name: 'Computer Science Engineering'}|||
||Output Json|list of {id: 1, name: 'Computer Science Engineering'}|{id: 1, name: 'Computer Science Engineering'}|||
||/department/:department_id|Get specific department|X|X|Delete specific department|
||Input Json|No Json|||No Json|
||Output Json|{id: 1, name: 'Computer Science Engineering'}|||No Json|
||/department/name/:name|Get department by name|X|X|X|
||Input Json|No Json||||
||Output Json|{id: 1, name: 'Computer Science Engineering'}||||
|University|/university|Get all universities|Create new university|X|X|
||Input Json|No Json|{name: 'Seoul National University', domain: 'snu.ac.kr'}|||
||Output Json|list of {id: 1, name: 'Seoul National University', domain: 'snu.ac.kr'}|{id: 1, name: 'Seoul National University', domain: 'snu.ac.kr'}|||
||/university/:university_id|Get specific university|X|X|Delete specific university|
||Input Json|No Json|||No Json|
||Output Json|{id: 1, name: 'Seoul National University', domain: 'snu.ac.kr'}|||No Json|
||/university/name/:name|Get university by name|X|X|X|
||Input Json|No Json||||
||Output Json|{id: 1, name: 'Seoul National University', domain: 'snu.ac.kr'}||||
|Background|/background|Get list of all backgrounds|Create new background|X|X|
||Input Json|No Json|{name: 'green'}|||
||Output Json|list of {id: 1, name: 'green'}|{id: 1, name: 'green'}|||
||/background/:background_id|Get specific background|X|X|Delete specific background|
||Input Json|No Json|||No Json|
||Output Json|{id: 1, name: 'green'}|||No Json|
|Language|/language|Get list of all languages|Create new language|X|X|
||Input Json|No Json|{name: 'English'}|||
||Output Json|list of {id: 1, name: 'English'}|{id: 1, name: 'English'}|||
||/language/:language_id|Get specific language|X|X|Delete specific language|
||Input Json|No Json|||No Json|
||Output Json|{id: 1, name: 'English'}|||No Json|
|Image|/image|Get all images|Create new image|X|X|
||Input Json|No Json|No Json|||
||Output Json|list of {id: 1, name: '/image/anyimageurl.jpg'}|{id: 1, name: '/image/anyimageurl.jpg'}|||
||/image/:image_id|Get specific image|X|X|Delete specific image|
||Input Json|No Json|||No Json|
||Output Json|{id: 1, name: '/image/anyimageurl.jpg'}|||No Json|

| **Model** | **API** | **GET** | **POST** | **PUT** | **DELETE** | 
| ---------- | ---------- | ---------- | ---------- | ---------- | ---------- |
|Event|/event|Get list of all events|X|X|X|
||Input Json|No Json||||
||Output Json|list of {id: 1, title: 'Event Title', place: 'Event Place', date: '2020-11-05', category: 1, tag: [1, 2], group: 1, begin_time: '14:20:00', end_time: '16:40:00', last_editor: 1, image: [], content: 'Event Content', likes: [1], brings: [1]}||||
||/event/simple|Get list of simple info of all events|X|X|X|
||Input Json|No Json||||
||Output Json|list of {id: 1, title: 'Event Title', date: '2020-11-05', category: 1, group: 1, begin_time: '14:20:00', end_time: '16:40:00'}||||
||/event/filtered|X|Get list of events filtered by requests|X|X|
||Input Json||{filter_options: {including: ['Waffle'], tag: [1, 3], category: [1, 4], group: ['like', 'my'], event: ['like'], date: {begin_date: '2020-11-05', end_date: '2020-11-06'}}, sort_options: ['date'], count_options: {from: 20, num: 10}}|||
||Output Json||list of {id: 1, title: 'Event Title', date: '2020-11-05', category: 1, group: 1, begin_time: '14:20:00', end_time: '16:40:00'}|||
||/event/create|X|Create new event|X|X|
||Input Json||{title: 'Event Title', place: 'Event Place', date: '2020-11-05', category: 1, tag: [1, 2], group: 1, begin_time: '14:20:00', end_time: '16:40:00', last_editor: 1, image: [], content: 'Event Content'}|||
||Output Json||{id: 1, title: 'Event Title', place: 'Event Place', date: '2020-11-05', category: 1, tag: [1, 2], group: 1, begin_time: '14:20:00', end_time: '16:40:00', last_editor: 1, image: [], content: 'Event Content', likes: [], brings: []}|||
||/event/:event_id/full|Get specific event|X|Edit specific event|Delete specific event|
||Input Json|No Json||{title: 'Event Title', place: 'Event Place', date: '2020-11-05', category: 1, tag: [1, 2], group: 1, begin_time: '14:20:00', end_time: '16:40:00', last_editor: 1, image: [], content: 'Event Content'}|No Json|
||Output Json|{id: 1, title: 'Event Title', place: 'Event Place', date: '2020-11-05', category: 1, tag: [1, 2], group: 1, begin_time: '14:20:00', end_time: '16:40:00', last_editor: 1, image: [], content: 'Event Content', likes: [1], brings: [1]}||{id: 1, title: 'Event Title', place: 'Event Place', date: '2020-11-05', category: 1, tag: [1, 2], group: 1, begin_time: '14:20:00', end_time: '16:40:00', last_editor: 1, image: [], content: 'Event Content', likes: [1], brings: [1]}|No Json|
||/event/:event_id|Get simplified info about specific event|X|X|X|
||Input Json|No Json||||
||Output Json|{id: 1, title: 'Event Title', date: '2020-11-05', category: 1, group: 1, begin_time: '14:20:00', end_time: '16:40:00'}||||
||/event/recommend|X|Get recommendation about events|X|X|
||Input Json||{num: 1}|||
||Output Json||list of {id: 1}|||

| **Model** | **API** | **GET** | **POST** | **PUT** | **DELETE** | 
| ---------- | ---------- | ---------- | ---------- | ---------- | ---------- |
|Group|/group|Get list of all groups|X|X|X|
||Input Json|No Json||||
||Output Json|list of {id: 1, name: 'Group Name', member: [1, 2], admin: [1], king: 1, likes_group: [1, 2], gets_notification: [1], join_requests: [3], profile: 1, description: 'Group Description', privacy: 1}||||
||/group/simple|Get list of simple info of all groups|X|X|X|
||Input Json|No Json||||
||Output Json|list of {id: 1, name: 'Group Name', king: 1, description: 'Group Description', privacy: 1}||||
||/group/filtered|X|Get list of groups filtered by requests|X|X|
||Input Json||{filter_options: {including: ['Waffle'], group: ['like', 'my']}, sort_options: ['likes'], count_options: {from: 20, num: 10}}|||
||Output Json||list of {id: 1, name: 'Group Name', king: 1, description: 'Group Description', privacy: 1}|||
||/group/create|X|Create new group|X|X|
||Input Json||{name: 'Group Name', king: 1, description: 'Group Description'}|||
||Output Json||{id: 1, name: 'Group Name', king: 1, description: 'Group Description', privacy: 1}|||
||/group/:group_id/full|Get specific group|X|X|Delete specific group|
||Input Json|No Json|||No Json|
||Output Json|{id: 1, name: 'Group Name', member: [1, 2], admin: [1], king: 1, likes_group: [1, 2], gets_notification: [1], join_requests: [3], profile: 1, description: 'Group Description', privacy: 1}|||No Json|
||/group/:group_id|Get simplified info about specific group|X|X|X|
||Input Json|No Json||||
||Output Json|{id: 1, name: 'Group Name', king: 1, description: 'Group Description', privacy: 1}||||
||/group/:group_id/member|X|X|Add/Expel member|X|
||Input Json|||{user: 1, operation: 'add'}||
||Output Json|||No Json||
||/group/:group_id/admin|X|X|Authorize/De-authorize administrator|X|
||Input Json|||{user: 1, operation: 'remove'}||
||Output Json|||No Json||
||/group/:group_id/king|X|X|Change king to specific user|X|
||Input Json|||{user: 1}||
||Output Json|||No Json||
||/group/:group_id/change_profile|X|X|Change profile image|X|
||Input Json|||{profile: 1}||
||Output Json|||No Json||
||/group/:group_id/change_privacy|X|X|Change privacy|X|
||Input Json|||{privacy: 1}||
||Output Json|||No Json||
||/group/search/:including|Search group with query|X|X|X|
||Input Json|No Json||||
||Output Json|list of {id: 1, name: 'Group Name', profile: 1, description: 'Group Description'}||||

| **Model** | **API** | **GET** | **POST** | **PUT** | **DELETE** | 
| ---------- | ---------- | ---------- | ---------- | ---------- | ---------- |
|Event_report|/event_report|Get list of all event reports|Create new event report|X|X|
||Input Json|No Json|{event: 1, content: 'Spam'}|||
||Output Json|list of {id: 1, event: 1, reporter: 1, content: 'Spam'}|{id: 1, event: 1, reporter: 1, content: 'Spam'}|||
||/event_report/:event_report_id|Get specific event report|X|X|Delete specific event report|
||Input Json|No Json|||No Json|
||Output Json|{id: 1, event: 1, reporter: 1, content: 'Spam'}|||No Json|
||/event_report/event/:event_id|Get list of event reports by event|X|X|X|
||Input Json|No Json||||
||Output Json|list of {id: 1, event: 1, reporter: 1, content: 'Spam'}||||
|Group_report|/group_report|Get list of all group reports|Create new group report|X|X|
||Input Json|No Json|{group: 1, content: 'Inappropriate'}|||
||Output Json|list of {id: 1, group: 1, reporter: 1, content: 'Inappropriate'}|{id: 1, group: 1, reporter: 1, content: 'Inappropriate'}|||
||/group_report/:group_report_id|Get specific group report|X|X|Delete specific group report|
||Input Json|No Json|||No Json|
||Output Json|{id: 1, group: 1, reporter: 1, content: 'Inappropriate'}|||No Json|
||/group_report/group/:group_id|Get list of group reports by group|X|X|X|
||Input Json|No Json||||
||Output Json|list of {id: 1, group: 1, reporter: 1, content: 'Inappropriate'}||||

### Model

| **Model** | **Field name** | **Type** |
| ---------- | ---------- | ---------- |
|User|username|Char Field(max_length = 30)|
||first_name|Text Field|
||last_name|Text Field|
||password|Char Field(max_length = 30)|
||email|Text Field|
|UserPreference|user|Foreign Key(User)|
||university|Foreign Key(University)|
||department|Foreign Key(Department)|
||profile|Foreign Key(Image)|
||background|Foreign Key(Background)|
||language|Foreign Key(Language)|
||likes|ManyToMany Field(Event)|
||brings|ManyToMany Field(Event)|
||join_requests|ManyToMany Field(Group)|
||likes_group|ManyToMany Field(Group)|
||gets_notification|ManyToMany Field(Group)|
|Event|title|Char Field(max_length = 64)|
||category|Foreign Key(Category)|
||tag|ManyToMany Field(Tag)|
||group|Foreign Key(Group)|
||place|Text Field|
||date|Date Field|
||begin_time|Time Field|
||end_time|Time Field|
||content|Text Field|
||image|ManyToMany Field(Image)|
||last_editor|Foreign Key(User)|
|Category|name|Char Field(max_length = 30)|
|Tag|name|Char Field(max_length = 30)|
|Group|name|Char Field(max_length = 30)|
||member|ManyToMany Field(User)|
||admin|ManyToMany Field(User)|
||king|Foreign Field(User)|
||description|Text Field|
||profile|Foreign Key(Image)|
||privacy|Integer Field|
|EventReport|event|Foreign Key(Event)|
||reporter|Foreign Key(User)|
||content|Text Field|
|GroupReport|group|Foreign Key(Group)|
||reporter|Foreign Key(User)|
||content|Text Field|
|Department|name|Char Field(max_length = 30)|
|University|name|Char Field(max_length = 30)|
||domain|Char Field(max_length = 30)|
|Image|image_file|Image Field|
|Background|name|Char Field(max_length = 30)|
|Language|name|Char Field(max_length = 30)|



## Implementation Plan
In our service, the key feature is writing and posting events in the public calendar. To implement this, the group feature must be implemented in advance since the event host is a member of a group. Due to priority, tasks on the same page, such as sorting and filtering in the public calendar, are separately assigned to sprints. Tasks in sprints are assigned in order to remove dependencies.  
      
Every feature needed for writing and posting events in the public calendar are assigned to sprint 3. After accomplishing sprint 3, the user could create a group and manage group members. Also, the user could write an event as the host. At this point, models and api in the backend are almost implemented except the filtering, sorting, and recommendation system.    
    
Several features for user’s convenience are assigned to sprint 4. Like, bring, and getting notification features enable users to express interests in events and groups. Then, the private calendar displays the user’s customized calendar. Since there are a few tasks in the backend, we will mainly focus on the frontend.    
    
The remaining features are assigned to sprint 5. They contain the challenging features such as filtering, sorting, and recommendation system. Also, report, about, privacy, terms are additional features for completeness of our service.     
    
The concentration of frontend and backend in each sprint differs, and our members will develop both frontend and backend.

| **Page** | **Feature** | **Difficulties** | **Time (hours)** | **Sprints** | **Person** | **Challenge** |
| ---------- | ---------- | ---------- | ---------- | ---------- | ---------- | ---------- |
|Sign in/up|Sign up|2|1|3|이래건|Sign up via email link|
||Sign in with id and password|1|0.5|3|이래건||
||Sign in as a guest|1|0.5|3|이래건||
||Change password when forgotten|1|0.5|3|이래건|Send temporary password to email|
|My Page|Click profile menu, my page button and go to my page|1|0.5|4|김재우||
||Modify profile|1|0.5|4|김재우||
||Change password|1|0.5|4|김재우||
||Change preferences|1|0.5|4|김재우||
|Public calendar|Go to public calendar and change view (calendar view/ list view)|2|3|3|신동민||
||Change month in calendar view|1|1|3|신동민||
||Filtering|4|1d|5|김재우, 오승택|Filter with chosen options|
||Sorting|5|7d|5|김재우, 신동민, 오승택, 이래건|AI recommendation|
||View modal window of specific date|3|2|3|오승택||
|Details|View event details|2|1|3|오승택||
||Post new event|3|2|3|오승택||
||Edit event|3|2|3|오승택||
||Like/unlike event|1|0.5|4|이래건||
||Bring/unbring event|2|1|4|신동민||
|Private Calendar|Go to public calendar and change view (calendar view/ list view)|2|3|4|신동민||
||Change month in calendar view|1|1|4|신동민||
||Filtering|4|1d|5|김재우, 신동민|Filter with chosen options|
||Sorting|5|7d|5|김재우, 신동민, 오승택, 이래건|AI recommendation|
|Group Search|Go to group search page and view my groups|2|3|3|오승택||
||View liked groups, and recommended groups|5|3d|5|오승택, 이래건|Categorize groups and sort by likes, recommendation|
||Search groups|4|3|5|오승택|Search with keywords|
|Group Details|Go to group details page and view group details|2|1|3|김재우||
||Join group|2|1|3|김재우||
||Like/Unlike group|1|0.5|4|김재우||
||Get/Unget notification|3|3|4|김재우|Send notification of posted event to notified users|
|Create Group|Create new group|2|1|3|오승택||
|Group Setting|Modify profile|1|0.5|3|오승택||
||Manage members|1|2|3|이래건||
||Change privacy|1|0.5|4|오승택||
|Report|Report event/group|2|1|5|김재우||
|About|View “about”|1|0.5|5|이래건||
|Privacy|View “privacy”|1|0.5|5|신동민||
|Terms|View “terms”|1|0.5|5|오승택||

## **Testing Plan**<br />
### Unit Test
We will test all components and modules. The code will be tested using the following framework, over 90% coverage.
        
 - React: Jest & Enzyme    
 - Django: Python unit test    
    
### Functional Test
We will test RESTful API through django python unit test as in hw4. Since we use SendGrid to send an email, we will test it too.    
    
 - Django: Python unit test    
 - SendGrid: manual testing    
    
### Integration Test
We will use Travis CI for integration tests, including checking coding style.    
      
 - Travis CI    
    