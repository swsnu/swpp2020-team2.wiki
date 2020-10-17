# Almanac
Project Requirement and Specification Document

2020/10/17 version 1.0

## Project Abstract
Almanac integrates all types of student-hosting events, posted to the page by groups. Almanac consists of three main highest logical divisions: **public calendar**, **private calendar** and **group**. Any university member can make an Almanac account using email, and access to the according university’s public calendar. The registered events are classified in 8 categories, such as performance, market, competition or seminar. Public calendar has two view styles, calendar view and list view. In calendar view, each event is expressed as a colored icon of categories on its date. In list view, the events are displayed as a list. The events can be filtered or sorted by the options chosen by the user. They can access the detail pages of events, containing title, group, place and contents, by clicking the date and the event sequentially. Also, on the right side, events of the week are displayed in order of popularity. One can like an event or bring an event to one’s private calendar. Users as hosts can organize groups, such as clubs and student councils, in order to post events. Users as observers can like groups and notice hosting events in group pages. Almanac has a recommendation system for suggesting groups or events to users.

## Document Revision History

> Rev. 1.0 2020-10-17 - initial version

## Customer
Currently, student-hosting events in the university are announced on the official website or a group chat room of each department. These are shared only through the ear of acquaintances or SNS services. As a result, even if there is an event that one is interested in, one does not know unless one has acquaintances around one. Because of the need to gather information on the student-hosting events in one place, we would like to provide Almanac to:
* university students who are interested in student-hosting events
* event organizers who want to post their events.
Initially, Almanac will only target Seoul National University students. This service will later expand to other universities.

## Competitive Landscape
* **KakaoTalk** is a chat service, currently popularly used by university students. Almost every notification for departments and clubs is delivered by the chat rooms. Nevertheless, because it is a chat service for general use, events are usually expressed in plain texts. Users cannot get structured information from unformatted event posts.
* **Facebook** is a widely-used social networking service. Student-hosting events are often advertised through the service. As posts are sorted from the latest upload, it is difficult to find event-related posts from all posts of the group, or collect events from multiple groups.
* **Everytime** is a community, mainly focusing on university students. Student-hosting events are often advertised through the service. Everytime does not provide services to gather events in a calendar form, or to organize groups for centralization and recommendation of events.
* **mySNU calendar** is a calendar service for SNU students. mySNU calendar notifies official events of SNU and personal assignment or examination events. However, the interaction such as uploading and watching student-hosting events is impossible. It does not provide similar interfaces to other university students.
* **Google calendar** is a calendar service with many users due to the popularity of Google and Android. It provides many functions such as sharing events through calendars. The sharing function is mainly for individual-individual interactions, so it does not fit to advertising university events to all students.

## User Stories
### Actors
* SNU students: SNU hosts + SNU observers
* SNU hosts: host and register events
* SNU observers: see and bring events

### Story #1: Sign up
* 🏁 Feature: Sign up (make a new account)
* 🎭 Actors: SNU students
* ❔ Precondition: User has not created an account with the university email
* ⚡ Trigger: User accesses the main page
* ⏯️ Scenario:
  1. The main page shows a form for university and email.
  2. A user chooses a university from a dropdown menu, writes the university email address and clicks a sign up button.
  3. The page shows a text, “The link for signing up is sent to your email”. The user gets verification mail through his/her email.
  4. The user clicks a link in the mail which redirects to sign up page.
  5. The sign up page shows a form for ID, password, password confirmation, name, and department and a link to terms of service.
  6. The user fills out the forms and clicks the submit button.
  7. The user becomes logged in and is redirected to the public calendar page.
* ❗ Exception:
  1. The user does not choose a university.
  2. The email has a different domain compared to the chosen university.
  3. The email does not exist. 
  4. The user puts an already existing ID.
  5. The user does not fill all forms in the sign up page.
  6. Values in Password and Password confirmation are different.
* 🧪 Acceptance Test:
  1. **Given** the user has chosen “Seoul National University” and written `example@snu.ac.kr` in an email address form **When** the user clicks sign up button **Then** the user should see “The link for signing up is sent to your email” and the mail which contains the sign up link should be sent to `example@snu.ac.kr`.
  2. **Given** the user has given ID not already taken, same password to password and password confirmation, name, department to create an account **When** the user clicks a submit button **Then** the account with given information(ID, password, name, department) should be created and the user should be logged in and redirected to the public calendar page.
### Story #2: Sign in
* 🏁 Feature: Sign in
* 🎭 Actors: SNU students
* ❔ Precondition: User who has an account has not signed in yet
* ⚡ Trigger: User accesses the main page
* ⏯️ Scenario:
  1. The main page shows a form for ID and password.
  2. The user fills out ID and password and clicks the sign in button. 
  3. The user becomes logged in and is redirected to the public calendar page.
* ❗ Exception:
  1. There is no user matching the provided ID and password.
  2. The user does not fill ID or password.
* 🧪 Acceptance Test:
  1. **Given** the user has created an account of which ID is `exampleid`, password is `examplepw` and filled out the form (`exampleid` and `examplepw` respectively) **When** the user clicks sign in button **Then** the user should be logged in with the corresponding account and redirected to the public calendar page.
### Story #3: Change password when forgotten
* 🏁 Feature: Change password when the user forgets his/her own password
* 🎭 Actors: SNU students
* ❔ Precondition: User who has an account has not signed in yet
* ⚡ Trigger: User clicks “Forgot Password?” link in the main page
* ⏯️ Scenario:
  1. The reset password page shows a form for ID and email.
  2. The user fills out the form and clicks the submit button.
  3. The email which contains the temporary new password is sent to the email.
* ❗ Exception:
  1. There is no user matching the provided ID and email.
  2. The user does not fill ID or email.
* 🧪 Acceptance Test:
  1. **Given** the user has not logged in yet **When** the user clicks “Forgot Password?” link in the main page **Then** the user should be redirected to reset password page.
  2. **Given** the user has created an account of which ID is `exampleid` and email is `example@snu.ac.kr` and filled out the form (`exampleid` and `example@snu.ac.kr` respectively) in the reset password page **When** the user clicks the submit button **Then** the mail that contains temporary new password should be sent to `example@snu.ac.kr`
### Story #4: Sign in as guest
* 🏁 Feature: Sign in as guest
* 🎭 Actors: Anyone interested in university events
* ❔ Precondition: User has not signed in yet
* ⚡ Trigger: User clicks “Sign in as guest” link in the main page.
* ⏯️ Scenario:
  1. The sign in as a guest page shows a dropdown menu for university.
  2. The user chooses a university and clicks the sign in button. 
  3. The user becomes logged in as a guest and is redirected to the public calendar page of the chosen university.
* ❗ Exception:
  1. The user does not choose a university.
* 🧪 Acceptance Test:
  1. **Given** the user has not been signed in yet **When** the user clicks sign in as a guest button **Then** the user should be redirected to the sign in as a guest page.
  2. **Given** the user choose SNU from dropdown menu **When** the user clicks sign in button **Then** the user should be logged in as a guest and redirected to the public calendar page
### Story #5: Log out
* 🏁 Feature: Log out
* 🎭 Actors: SNU students
* ❔ Precondition: User has signed in
* ⚡ Trigger: User clicks “Log out” button from the profile menu
* ⏯️ Scenario:
  1. The user is logged out and redirected to the main page.
* 🧪 Acceptance Test:
  1. **Given** the user has signed in **When** the user clicks “Log out” button	**Then** the user is logged out and redirected to the main page.
### Story #6: My Page
### Story #6-1: See My Page
* 🏁 Feature: See My page
* 🎭 Actors: SNU students
* ❔ Precondition: User has signed in
* ⚡ Trigger: User clicks “My page” button from the profile menu
* ⏯️ Scenario:
  1. My page shows three tabs, Profile, Change password, Preference. As “Profile” is chosen as default, my page shows name, ID, university, department, and email.
  2. The user clicks a Change password tab.
  3. My page shows a form for current password, new password, confirm new password.
  4. The user clicks a Preferences tab.
  5. My page shows a dropdown menu for language and buttons for background color.
  6. The user clicks a Profile tab.
  7. My page shows name, ID, university, department, and email (again).
* 🧪 Acceptance Test:
  1. **Given** the user has signed in **When** the user clicks “My page” button from the profile menu **Then** the user should be redirected to my page and “Profile” should be chosen as default.
  2. **Given** the user has signed in **When** the user clicks a Profile tab in my page	**Then** my page should display name, ID, university, department, and email.
  3. **Given** the user has signed in **When** the user clicks a Change password tab in my page	**Then** my page should display a form for current password, new password, confirm new password.
  4. **Given** the user has signed in **When** the user clicks a Preference tab in my page **Then** my page should display a dropdown menu for language and buttons for background color.
### Story #6-2: Modify Profile
* 🏁 Feature: Modify Profile
* 🎭 Actors: SNU students
* ❔ Precondition: User has signed in
* ⚡ Trigger: User clicks “My page” button from the profile menu or clicks “Profile” tab from My page
* ⏯️ Scenario:
  1. The user modifies name or department, or profile image by clicking the pencil icon and choosing a new image.
  2. The user clicks the “Complete” button.
  3. The modification is saved.
* ❗ Exception:
  1. The user leaves blank in name.
* 🧪 Acceptance Test:
  1. **Given** the user has signed in **When** the user modify name from `Son Heungmin` to `Park Jisung` and clicks the “Complete” button **Then** the user’s name should become `Park Jisung`.
  2. **Given** the user has signed in **When** the user modify profile image from an apple image to an orange image and clicks the “Complete” button **Then** the user’s profile image should become an orange image.	
  3. **Given** the user has signed in **When** the user modify department from 'Computer Science and Engineering' to 'Mathematical Sciences' and clicks the “Complete” button **Then** the user’s department should become Mathematical Sciences.
### Story #6-3: Change password
* 🏁 Feature: Change password
* 🎭 Actors: SNU students
* ❔ Precondition: User has signed in and is in the My page
* ⚡ Trigger: User clicks “Change password” tab from My page
* ⏯️ Scenario:
  1. The page shows a form for the current password, new password, and confirm new password.
  2. The user fills the current password to the current password box and new password to both the new password and the confirm new password box.
  3. The user clicks the “Complete” button.
  4. The modification is saved.
* ❗ Exception:
  1. The current password is not correct.
  2. New password or New password confirmation is blank.
  3. Values in New password and New password confirmation are different.
  4. Values in Current password and New password are same.
* 🧪 Acceptance Test:
  1. **Given** the user whose password is `examplepw` has signed in **When** the user fills out the form in Change Password tab (`examplepw`, `examplepw2`, `examplepw2` respectively) **Then** the user’s password should become `examplepw2`.
### Story #6-4: Change Preferences
* 🏁 Feature: Change preferences
* 🎭 Actors: SNU students
* ❔ Precondition: User has signed in and is in the My page
* ⚡ Trigger: User clicks “Preference” tab from My page
* ⏯️ Scenario:
  1. The page shows a form for language and background color.
  2. The user chooses language from a dropdown menu.
  3. The user chooses a background color.
  4. The user clicks the “Complete” button.
  5. The modification is saved.
* 🧪 Acceptance Test:
  1. **Given** the user whose language is Korean and background color is white has signed in **When** the user chooses language as English and background color as green **Then** the user’s language should become English and background color should become green.
### Story #7: Public Calendar Page
### Story #7-1: Change view in Public Calendar 
* 🏁 Feature: Change view in Public Calendar
* 🎭 Actors: SNU students
* ❔ Precondition: User has signed in and is in the public calendar page
* ⚡ Trigger: User signs in or clicks public calendar tab
* ⏯️ Scenario:
  1. The public calendar page shows “options” on the left, calendar in the middle and “Events of the Week” on the right.
  2. The user clicks “Calendar” button in the View menu on the left.
  3. The public calendar page shows events in Calendar view.
  4. The user clicks “List” button in the View menu on the left.
  5. The public calendar page shows events in List view. like bring
* 🧪 Acceptance Test:
  1. **Given** the user is in Calendar view **When** the user clicks the List view **Then** the user should see the List view of the public calendar
  2. **Given** the user is in List view **When** the user clicks the Calendar view **Then** the user should see the Calendar view of the public calendar
### Story #7-2: Change month in Public Calendar 
* 🏁 Feature: Change month in Public Calendar
* 🎭 Actors: SNU students
* ❔ Precondition: User has signed in and is in the Calendar view of the public calendar page
* ⚡ Trigger: User signs in or clicks public calendar tab
* ⏯️ Scenario:
  1. The user clicks the next month button.
  2. The public calendar shows the events of the next month.
  3. The user clicks the previous month button.
  4. The public calendar shows the events of the previous month.
  5. The user clicks the year number.
  6. The public calendar shows the year box.
  7. The user changes year in the year box.
  8. The public calendar shows the events of the corresponding year and month.
  9. The user clicks the month number.
  10. The public calendar shows the month box.
  11. The user changes month in the month box.
  12. The public calendar shows the events of the corresponding year and month.
* 🧪 Acceptance Test:
  1. **Given** the user is in Calendar view which shows September, 2020                                                            **When** the user clicks the next month button                                                                **Then** the user should see the events of October, 2020.
  2. **Given** the user is in Calendar view which shows September, 2020 	                                                              **When** the user clicks the previous month button                                                                **Then** the user should see the events of August, 2020.
  3. **Given** the user is in Calendar view which shows September, 2020 	                                                              **When** the user clicks the year box and changes year to 2018                                                               **Then** the user should see the events of September, 2018.
  4. **Given** the user is in Calendar view which shows September, 2020 	                                                              **When** the user clicks the month box and changes month to January                                                               **Then** the user should see the events of January, 2020.
### Story #7-3: Filtering in Public Calendar
* 🏁 Feature: Filter in Public Calendar
* 🎭 Actors: SNU students
* ❔ Precondition: User has signed in and is in the Public Calendar page.
* ⚡ Trigger: User signs in or clicks public calendar tab.
* ⏯️ Scenario:
  1. The user writes single or multiple words for Including.
  2. The public calendar filters the events of which details include the words in Including form.
  3. The user selects several tags such as “춤” or “그림”. Tags include classification tags such as “공연”, “전시회” or “일일호프”.
  4. The public calendar filters the events of which tags include every selected tag.
  5. The user selects single or multiple group options for Group.
  6. The public calendar shows only the events matching with the conditions. If the user selects “like”, it should show only the events from the group he/she liked.
  7. The user selects the “like” option for Event.
  8. The public calendar shows only the events the user liked.
  9. The user clicks the “List” button in the View menu on the left.
  10. The public calendar page shows events in List view.
  11. The user selects date range for filtering options.
  12. The public calendar shows only the events in the corresponding date range.
* 🧪 Acceptance Test:
  1. **Given** two events whose details are respectively “Hi apple”, and “Hi orange” **When** the user writes “apple” in Including form 					**Then** only the former event should be displayed.
  2. **Given** two events whose details are respectively “Hi apple”, and “Hi orange” **When** the user writes “Hi” and ”apple” in Including form 			**Then** only the former event should be displayed.
  3. **Given** three events A, B, C whose details are respectively “High fidelity”, “Photograph Internet” and “Highlight dance”                                                                    **When** the user writes “Hi” in Including form 		                       	**Then** only events A and C should be displayed.
  4. **Given** an event whose only tags are “그림”, “전시회”, and the other event whose only tags are “와플”, “장터”                                                                                                         **When** the user selects “그림” in tags form 					**Then** only the former event should be displayed.
  5. **Given** an event whose only tags are “그림”, “전시회”, and the other event whose only tags are “그림”, “장터”                                                                                                         **When** the user selects “그림” and “전시회" in tags form 		              	**Then** only the former event should be displayed.
  6. **Given** the user liked the group “Zero” but not “UPnL” and two events are respectively from “Zero” and “UPnL” 						**When** the user selected “like” option in Group form 				**Then** only the former event should be displayed.
  7. **Given** the user is a member of “Zero” but not of “UPnL” and two events are respectively from “Zero” and “UPnL” 						**When** the user selected “my” option in Group form 				**Then** only the former event should be displayed.
  8. **Given** the user who has liked event A, not B                                                    **When** the user selected “like” in event filter options 				**Then** only event A should be displayed.
  9. **Given** the user is in the List view and two events have dates respectively 21st September 2020, 30th September 2020                                                     **When** the user selected the date range from 20th September 2020, to 25th September 2020									**Then** only the former event should be displayed.
### Story #7-4: Sorting in Public Calendar 
* 🏁 Feature: Sort in Public Calendar
* 🎭 Actors: SNU students
* ❔ Precondition: User has signed in and is in the Public Calendar page.
* ⚡ Trigger: User clicks List button in the public calendar page.
* ⏯️ Scenario:
  1. When no option is selected, all the events (of the month if in the calendar view) are displayed in the public calendar.
  2. The user selects “recent first” from a dropdown menu for sorting options.
  3. The events should be sorted by the date.
  4. The user selects “most liked first” from a dropdown menu for sorting options.
  5. The events should be sorted by the like count.
  6. The user selects “most brought first” from a dropdown menu for sorting options.
  7. The events should be sorted by the bring count.
  8. The user selects “AI recommendation” from a dropdown menu for sorting options.
  9. The events should be sorted by AI recommendation.
* 🧪 Acceptance Test:
  1. **Given** three events A, B, C, whose dates are respectively 21st September 2020, 30th September 2020, 12th September 2020                                         **When** the user selects “recent first” for sorting options                                      **Then** the events should be displayed in order as follows B, A, C.
  2. **Given** three events A, B, C, whose like counts are respectively 100, 5, 20                                         **When** the user selects “most liked first” for sorting options                                      **Then** the events should be displayed in order as follows A, C, B.
  3. **Given** three events A, B, C, which were brought by respectively 10, 20, 30 users                                                                                                           **When** the user selects “most brought first” for sorting options                                      **Then** the events should be displayed in order as follows C, B, A.
  4. **Given** the user has liked only the events whose tags includes “공연”, and an event whose only tag is “공연”, and the other event whose only tag is “장터”                                       **When** the user selects “AI recommendation” for sorting options                                      **Then** the former event should have higher possibility to come first.
### Story #7-5: Date in Public Calendar
* 🏁 Feature: Shows all events in a specific date in Public Calendar
* 🎭 Actors: SNU students
* ❔ Precondition: User has signed in and is in the Calendar view of the Public Calendar tab.
* ⚡ Trigger: User clicks a date in the calendar view of the public calendar page.
* ⏯️ Scenario:
  1. The modal window shows the list of events of the chosen date maintaining filtering and sorting options. Each event has buttons for like/unlike, bring/unbring and report. Like and bring buttons have numbers to show how many liked/brought the events.
  2. The user, who has not liked the event, clicks “like” button of the event.
  3. The user’s like is saved and the like count of the event increases by one.
  4. The user, who has liked the event, clicks “unlike” button of the event.
  5. The user’s unlike is saved and the like count of the event decreases by one.
  6. The user, who has not brought the event, clicks “bring” button of the event.
  7. The bring count of the event increases by one and the event is brought to the user’s private calendar.
  8. The user, who has brought the event, clicks “unbring” button of the event.
  9. The bring count of the event decreases by one and the bringing of the event is cancelled in the user’s private calendar.
* 🧪 Acceptance Test: 
  1. **Given** the filtering options of which selected tag is “공연”, two events on 12th September, A and B, whose only tags are respectively “공연” and “장터”	**When** the user clicks the date 12th September 					**Then** only A should be displayed.
  2. **Given** an event whose like count is 3, and the user who has not liked the event yet                                            						**When** the user clicks “like” button of the event 					**Then** the user’s like should be saved and the like count of the event should be 4.
  3. **Given** an event whose like count is 4, and the user who has liked the event **When** the user clicks “unlike” button of the event 				**Then** the user’s unlike should be saved and the like count of the event should be 3.
  4. **Given** an event whose bring count is 6, and the user who has not brought the event 						               				**When** the user clicks “bring” button of the event 				**Then** the user’s bring should be saved and the bring count of the event should be 7.
  5. **Given** an event whose bring count is 7, and the user who has brought the event 											**When** the user clicks “unbring” button of the event 				**Then** the user’s unbring should be saved and the bring count of the event should be 6.
### Story #8: Details Page
### Story #8-1: See event details
* 🏁 Feature: See details of events
* 🎭 Actors: SNU observers
* ❔ Precondition: User has signed in
* ⚡ Trigger: User clicks the event in the list view or date modal window or events of the week of the public calendar page.
* ⏯️ Scenario:
  1. The user clicks the event.
  2. The user is redirected to an event detail page.
  3. The event detail page shows title, category, group, place, date, time, content, image, tag, and the last editor of the event and like/unlike, bring/unbring, report buttons.
* 🧪 Acceptance Test: 
  1. **Given** the user who has signed in and the event A of which detail is as follows - title : “Car Seminar”, category : “Seminar”, group : “Zero”, place : “301-204”, date : 26th October 2020,  time : 17:00-19:00, content : “Hi Car”, image : “Example.jpg”, tag : “Car”, last editor : “Son Heungmin” **When** the user clicks the event A **Then** the user should be redirected to the details page of event A and the page shows - title : “Car Seminar”, category : “Seminar”, group : “Zero”, place : “301-204”, date : 26th October 2020,  time : 17:00-19:00, content : “Hi Car”, image : “Example.jpg”, tag : “Car”, last editor : “Son Heungmin”
### Story #8-2: Post new event
* 🏁 Feature: Posts new event in Public Calendar
* 🎭 Actors: SNU event hosts
* ❔ Precondition: User has signed in and is a member of at least one group
* ⚡ Trigger: User clicks Post Button in the calendar/list view or date modal window of the public calendar page.
* ⏯️ Scenario:
  1. The user clicks Post Button.
  2. The user is redirected to an upload event page.
  3. The upload event page shows a form for title, category, group, place, date, time, content, image, tag.
  4. The user fills the form. The category and group form is a dropdown menu so that the user can only choose valid options.
  5. The user clicks the Save button.
  6. The new event is saved.
  7. The user is redirected to the saved event’s detail page.
  8. The new event is displayed in the public calendar.
* ❗ Exception:
  1. The user does not fill out one of the following: title, category, group, and date. 
* 🧪 Acceptance Test: 
  1. **Given** the user “Son Heungmin” who is a member of group “Zero”               **When** the user fills out the form(title : “Robot Seminar”, category : “Seminar”, group: “Zero”, date: 26th October 2020) and clicks Post button 	           **Then** the user should be redirected to the new event’s detail page and the event should be displayed in the public calendar and the detail of event should be as follows - title : “Robot Seminar”, category : “Seminar”, group: “Zero”, date: 26th October 2020, last editor : “Son Heungmin”.
### Story #8-3: Edit event
* 🏁 Feature: Edit a detail of an event
* 🎭 Actors: SNU event hosts
* ❔ Precondition: User has signed in and is a member of at least one group that has posted an event.
* ⚡ Trigger: User is in the event detail page of an event posted by the user’s group and clicks the “edit” button.
* ⏯️ Scenario:
  1. The user clicks the Edit button.
  2. The user is redirected to the upload event page.
  3. The upload event page shows a form for title, category, group, place, date, time, content, image, tag.
  4. The user modifies some detail of the event except the group.
  5. The user clicks the Save button.
  6. The modification is saved.
* ❗ Exception:
  1. The user does not fill out one of the following: title, category, and date. 
* 🧪 Acceptance Test:
  1. **Given** the user “Son Heungmin” who is a member of group “Zero”, and the event of which detail is as follows - title : “Robot Seminar”, category : “Festival”, group : “Zero”, place : “301-203”, date : 25th October 2020,  time : 15:00-17:00, content : “Hi robot”, image : None, tag : None, last editor : “Park Jisung”		                                                                               	**When** the user modifies the title to “Car Seminar”, the category to “Seminar”, the place to “301-204”, the date to 26th October 2020, the time to 17:00-19:00, the content to “Hi Car”, the image to “Example.jpg”, the tag to “Car”											**Then** the event should be modified as follows - title : “Car Seminar”, category : “Seminar”, group : “Zero”, place : “301-204”, date : 26th October 2020,  time : 17:00-19:00, content : “Hi Car”, image : “Example.jpg”, tag : “Car”, last editor : “Son Heungmin”
### Story #8-4: Like/Unlike event
* 🏁 Feature: Like/Unlike an event
* 🎭 Actors: SNU observers
* ❔ Precondition: User has signed in
* ⚡ Trigger: User is in the event detail page of an event or date modal window of the public calendar page and clicks like/unlike button.
* ❗ Exception:
  1. The user has signed in as a guest.
* ⏯️ Scenario:
  1. The user, who has not liked the event, clicks “like” button of the event.
  2. The user’s like is saved and the like count of the event increases by one.
  3. The user, who has liked the event, clicks “unlike” button of the event.
  4. The user’s unlike is saved and the like count of the event decreases by one.
* ❗ Exception:
  1. The user has signed in as a guest.
* 🧪 Acceptance Test:
  1. **Given** an event whose like count is three, and the user who has not liked the event yet                                            						**When** the user clicks “like” button of the event 					**Then** the user’s like should be saved and the like count of the event should be four.
  2. **Given** an event whose like count is four, and the user who has liked the event **When** the user clicks “unlike” button of the event 				**Then** the user’s unlike should be saved and the like count of the event should be three.
### Story #9: Private Calendar Page
### Story #9-1: Change view in Private Calendar 
* 🏁 Feature: Change view in Private Calendar
* 🎭 Actors: SNU students
* ❔ Precondition: User has signed in, not as a guest, and is in the private calendar page
* ⚡ Trigger: User clicks private calendar tab
* ⏯️ Scenario:
  1. The private calendar page shows “options” on the left, calendar in the middle and “Upcoming events” on the right. The calendar only shows the events the user brought.
  2. The user clicks “Calendar” button in the View menu on the left.
  3. The private calendar page shows events in Calendar view.
  4. The user clicks “List” button in the View menu on the left.
  5. The private calendar page shows events in List view.
* 🧪 Acceptance Test:
  1. **Given** the user is in Calendar view                                                               **When** the user clicks the List view                                                                
**Then** the user should see the List view of the private calendar
  2. **Given** the user is in List view 	                                                              **When** the user clicks the Calendar view                                                                **Then** the user should see the Calendar view of the private calendar
### Story #9-2: Change month in Private Calendar 
* 🏁 Feature: Change month in Private Calendar
* 🎭 Actors: SNU students
* ❔ Precondition: User has signed in, not as a guest, and is in the Calendar view of the private calendar page
* ⚡ Trigger: User signs in or clicks private calendar tab
* ⏯️ Scenario:
  1. The user clicks the next month button.
  2. The private calendar shows the events of the next month.
  3. The user clicks the previous month button.
  4. The private calendar shows the events of the previous month.
  5. The user clicks the year number.
  6. The private calendar shows the year box.
  7. The user changes year in the year box.
  8. The private calendar shows the events of the corresponding year and month.
  9. The user clicks the month number.
  10. The private calendar shows the month box.
  11. The user changes month in the month box.
  12. The private calendar shows the events of the corresponding year and month.
* 🧪 Acceptance Test:
  1. **Given** the user is in Calendar view which shows September, 2020                                                            **When** the user clicks the next month button                                                                **Then** the user should see the events of October, 2020.
  2. **Given** the user is in Calendar view which shows September, 2020 	                                                              **When** the user clicks the previous month button                                                                **Then** the user should see the events of August, 2020.
  3. **Given** the user is in Calendar view which shows September, 2020 	                                                              **When** the user clicks the year box and changes year to 2018                                                               **Then** the user should see the events of September, 2018.
  4. **Given** the user is in Calendar view which shows September, 2020 	                                                              **When** the user clicks the month box and changes month to January                                                               **Then** the user should see the events of January, 2020.
### Story #9-3: Filtering in Private Calendar
* 🏁 Feature: Filter in Private Calendar
* 🎭 Actors: SNU students
* ❔ Precondition: User has signed in, not as a guest and is in the Privacy Calendar page.
* ⚡ Trigger: User clicks private calendar tab.
* ⏯️ Scenario:
  1. The user writes single or multiple words for Including.
  2. The private calendar filters the events of which details include the words in Including form.
  3. The user selects several tags such as “춤” or “그림”. Tags include classification tags such as “공연”, “전시회” or “일일호프”.
  4. The private calendar filters the events of which tags include every selected tag.
  5. The user selects single or multiple group options for Group.
  6. The private calendar shows only the events matching with the conditions. If the user selects “like”, it should show only the events from the group he/she liked.
  7. The user selects the “like” option for Event.
  8. The private calendar shows only the events the user liked.
  9. The user clicks the “List” button in the View menu on the left.
  10. The private calendar page shows events in List view.
  11. The user selects date range for filtering options.
  12. The private calendar shows only the events in the corresponding date range.
* 🧪 Acceptance Test:
  1. **Given** two events whose details are respectively “Hi apple”, and “Hi orange” **When** the user writes “apple” in Including form 					**Then** only the former event should be displayed.
  2. **Given** two events whose details are respectively “Hi apple”, and “Hi orange” **When** the user writes “Hi” and ”apple” in Including form 			**Then** only the former event should be displayed.
  3. **Given** three events A, B, C whose details are respectively “High fidelity”, “Photograph Internet” and “Highlight dance”                                                                    **When** the user writes “Hi” in Including form 		                       	**Then** only events A and C should be displayed.
  4. **Given** an event whose only tags are “그림”, “전시회”, and the other event whose only tags are “와플”, “장터”                                                                                                         **When** the user selects “그림” in tags form 					**Then** only the former event should be displayed.
  5. **Given** an event whose only tags are “그림”, “전시회”, and the other event whose only tags are “그림”, “장터”                                                                                                         **When** the user selects “그림” and “전시회" in tags form 		              	**Then** only the former event should be displayed.
  6. **Given** the user liked the group “Zero” but not “UPnL” and two events are respectively from “Zero” and “UPnL” 						**When** the user selected “like” option in Group form 				**Then** only the former event should be displayed.
  7. **Given** the user is a member of “Zero” but not of “UPnL” and two events are respectively from “Zero” and “UPnL” 						**When** the user selected “my” option in Group form 				**Then** only the former event should be displayed.
  8. **Given** the user who has liked event A, not B                                                    **When** the user selected “like” in event filter options 				**Then** only event A should be displayed.
  9. **Given** the user is in the List view and two events have dates respectively 21st September 2020, 30th September 2020                                                     **When** the user selected the date range from 20th September 2020, to 25th September 2020									**Then** only the former event should be displayed.
### Story #9-4: Sorting in Private Calendar 
* 🏁 Feature: Sort in Private Calendar
* 🎭 Actors: SNU students
* ❔ Precondition: User has signed in, not as a guest and is in the Private Calendar page.
* ⚡ Trigger: User clicks the private calendar page.
* ⏯️ Scenario:
  1. When no option is selected, all the brought events (of the month if in the calendar view) are displayed in the private calendar.
  2. The user selects “recent first” from a dropdown menu for sorting options.
  3. The events should be sorted by the date.
  4. The user selects “most liked first” from a dropdown menu for sorting options.
  5. The events should be sorted by the like count.
  6. The user selects “most brought first” from a dropdown menu for sorting options.
  7. The events should be sorted by the bring count.
  8. The user selects “AI recommendation” from a dropdown menu for sorting options.
  9. The events should be sorted by AI recommendation.
* 🧪 Acceptance Test:
  1. **Given** three events A, B, C, whose dates are respectively 21st September 2020, 30th September 2020, 12th September 2020 **When** the user selects “recent first” for sorting options **Then** the events should be displayed in order as follows B, A, C.
  2. **Given** three events A, B, C, whose like counts are respectively 100, 5, 20 **When** the user selects “most liked first” for sorting options **Then** the events should be displayed in order as follows A, C, B.
  3. **Given** three events A, B, C, which were brought by respectively 10, 20, 30 users **When** the user selects “most brought first” for sorting options **Then** the events should be displayed in order as follows C, B, A.
  4. **Given** the user has liked only the events whose tags includes “공연”, and an event whose only tag is “공연”, and the other event whose only tag is “장터” **When** the user selects “AI recommendation” for sorting options **Then** the former event should have higher possibility to come first.
### Story #9-5: Date in Private Calendar
* 🏁 Feature: Shows all events in a specific date in Private Calendar
* 🎭 Actors: SNU students
* ❔ Precondition: User is signed in, not as a guest, and is in the Calendar view of the Private Calendar tab.
* ⚡ Trigger: User clicks a date in the calendar view of the private calendar page.
* ⏯️ Scenario:
  1. The modal window shows the list of events of the chosen date maintaining filtering and sorting options. Each event has buttons for like/unlike, unbring and report. Like and bring buttons have numbers to show how many liked/brought the events.
  2. The user, who has not liked the event, clicks “like” button of the event.
  3. The user’s like is saved and the like count of the event increases by one.
  4. The user, who has liked the event, clicks “unlike” button of the event.
  5. The user’s unlike is saved and the like count of the event decreases by one.
  6. The user, who has brought the event, clicks “unbring” button of the event.
  7. The bring count of the event decreases by one and the bringing of the event is cancelled in the user’s private calendar.
* 🧪 Acceptance Test: 
  1. **Given** the filtering options of which selected tag is “공연”, two events on 12th September, A and B, whose only tags are respectively “공연” and “장터”	**When** the user clicks the date 12th September 					**Then** only A should be displayed.
  2. **Given** an event whose like count is 3, and the user who has not liked the event yet                                            						**When** the user clicks “like” button of the event 					**Then** the user’s like should be saved and the like count of the event should be 4.
  3. **Given** an event whose like count is 4, and the user who has liked the event **When** the user clicks “unlike” button of the event 				**Then** the user’s unlike should be saved and the like count of the event should be 3.
  4. **Given** an event whose bring count is 7, and the user who has brought the event 											**When** the user clicks “unbring” button of the event 				**Then** the user’s unbring should be saved, which eliminates the event from the private calendar, and the bring count of the event should be 6.
### Story #9-6: Bring/Unbring event
* 🏁 Feature: Bring/Unbring an event
* 🎭 Actors: SNU observers
* ❔ Precondition: User has signed
* ⚡ Trigger: User is in the event detail page of an event or date modal window of the public calendar page and clicks bring/unbring button.
* ⏯️ Scenario:
  1. The user, who has not brought the event, clicks “bring” button of the event.
  2. The bring count of the event increases by one and the event is brought to the user’s private calendar.
  3. The user, who has brought the event, clicks “unbring” button of the event.
  4. The bring count of the event decreases by one and the bringing of the event is cancelled in the user’s private calendar.
* ❗ Exception:
  1. The user has signed in as a guest.
* 🧪 Acceptance Test:
  1. **Given** an event whose bring count is 6, and the user who has not brought the event 						               				**When** the user clicks “bring” button of the event 				**Then** the user’s bring should be saved and the bring count of the event should be 7.
  2. **Given** an event whose bring count is 7, and the user who has brought the event 											**When** the user clicks “unbring” button of the event 				**Then** the user’s unbring should be saved and the bring count of the event should be 6.
### Story #10: Group Search Page
### Story #10-1: View Groups
* 🏁 Feature: Shows groups
* 🎭 Actors: SNU students
* ❔ Precondition: User has signed in.
* ⚡ Trigger: User clicks the group tab.
* ⏯️ Scenario:
  1. The user clicks the group tab.
  2. The user is redirected to the group search page.
  3. The group search page shows search input bar, My Groups, Liked Groups, Other Recommended Groups, and Create group button.
* 🧪 Acceptance Test: 
  1. **Given** the user is a member of group “UPnL”  and liked the group, and is a member of group “Zero” but did not like the group, and is not a member of “wafflestudio” but liked the group, and is not a member of “HIS” and not liked the group										**When** the user clicks the group tab	 					**Then** the user should be redirected to the group home page and the group home page should show “UPnL” and “Zero” in My Groups, “UPnL” and “wafflestudio” in Liked Groups and “HIS” in Other Recommended Groups.
### Story #10-2: Search Groups
* 🏁 Feature: Search groups
* 🎭 Actors: SNU students
* ❔ Precondition: User has signed in and in the group search page.
* ⚡ Trigger: User writes single or multiple words in the search bar and types Enter or clicks the Search button.
* ⏯️ Scenario:
  1. The user writes single or multiple words in the search bar and types Enter or clicks the Search button.
  2. The user is redirected to the group search page.
  3. The group search page shows the groups of which title or description includes all of the words.
* 🧪 Acceptance Test: 
  1. **Given** the group “Zero” of which description is “this is automated driving club”, and the group “wafflestudio” of which description is “this is wafflestudio zero”, and the group “HIS” of which description is “the dance club one”   **When** the user searches “zero” in the search bar	 	 		**Then** the group “Zero” and “wafflestudio”, but not “HIS” should be displayed.
  2. **Given** the group “Zero” of which description is “Everyone come for waffles”, and the group “wafflestudio” of which description is “this is an app dev club”, and the group “HIS” of which description is “the dance club one”             **When** the user searches “waffle” in the search bar	 	 		**Then** the group “Zero” and “wafflestudio”, but not “HIS” should be displayed.
### Story #11: Group Details Page
### Story #11-1: View group details
* 🏁 Feature: Shows details of groups
* 🎭 Actors: SNU students
* ❔ Precondition: User has signed in and is in the group tab
* ⚡ Trigger: User clicks a group in the group home page or the group search page.
* ⏯️ Scenario:
  1. The user clicks a group in the group home page or the group search page.
  2. The user is redirected to the group detail page of the group.
  3. The group detail page shows group name, description, profile image, calendar, members, upcoming events, and Setting, Like/Unlike, Notification, Join, Report buttons.
* ❗ Exception:
  1. The group’s privacy setting does not accept the user to see group members.
* 🧪 Acceptance Test:  
  1. **Given** the group “Zero” of which description is “This is zero”, profile image is “Zero.jpg”, members are “Son Heungmin”, “Park Jisung”, and events are “Car Seminar” and “Robot Seminar”							**When** the user clicks the group “Zero”	 					**Then** the details of the group should be displayed.
### Story #11-2: Join group
* 🏁 Feature: Join a group
* 🎭 Actors: SNU students
* ❔ Precondition: User has signed in and is not a member of the group
* ⚡ Trigger: User is in the group detail page of a group and clicks the Join button.
* ⏯️ Scenario:
  1. The user clicks “join” button of the group.
  2. The join application is sent to the group.
* 🧪 Acceptance Test:
  1. **Given** a group “Zero” and the user who is not a member of the group “Zero”                                            **When** the user clicks the “join” button of the group detail page of “Zero”		**Then** the join application is sent to the group “Zero”.
### Story #11-3: Like/Unlike group
* 🏁 Feature: Like/Unlike a group
* 🎭 Actors: SNU students
* ❔ Precondition: User has signed in
* ⚡ Trigger: User is in the group detail page of a group and clicks the Like/Unlike button.
* ⏯️ Scenario:
  1. The user, who has not liked the group, clicks “like” button of the group.
  2. The user’s like is saved and the like count of the group increases by one.
  3. The user, who has liked the group, clicks “unlike” button of the group.
  4. The user’s unlike is saved and the like count of the group decreases by one.
* ❗ Exception:
  1. The user has signed in as a guest.
* 🧪 Acceptance Test:
  1. **Given** a group whose like count is three, and the user who has not liked the group yet                                            						**When** the user clicks “like” button of the group 					**Then** the user’s like should be saved and the like count of the group should be four.
  2. **Given** an group whose like count is four, and the user who has liked the group **When** the user clicks “unlike” button of the group 				**Then** the user’s unlike should be saved and the like count of the group should be three.
### Story #11-4: Group Notification
* 🏁 Feature: Get or Do not get notifications from the group
* 🎭 Actors: SNU students
* ❔ Precondition: User has signed in
* ⚡ Trigger: User is in the group detail page of a group and clicks the Notify/Unnotify button.
* ⏯️ Scenario:
  1. The user, who has not gotten notifications from the group, clicks the Notify button of the group.
  2. The user gets notifications from the group and the notification count of the group increases by one.
  3. The user, who has not gotten notifications from the group, clicks the Unnotify button of the group.
  4. The user stops getting notifications from the group and the notification count of the group decreases by one.
* ❗ Exception:
  1. The user has signed in as a guest.
* 🧪 Acceptance Test:
  1. **Given** the user who does not get notification from the group “Zero” of which notification count is 3  			                                                   **When** the user clicks the notify button of the group and the group post an event											**Then** the notification count of the group should be 4 and the user gets notified about the event.
  2. **Given** the user who gets notification from the group “Zero” of which notification count is 4                                                                                      **When** the user clicks the unnotify button of the group and the group post an event											**Then** the notification count of the group should be 3 and the user does not get notified about the event.
### Story #12: Group Setting Page
### Story #12-1: Create group
* 🏁 Feature: Creates new group
* 🎭 Actors: SNU students
* ❔ Precondition: User has signed in and is in the group search page
* ⚡ Trigger: User clicks the Create group button.
* ⏯️ Scenario:
  1. The user clicks the Create group button.
  2. The user is redirected to the make group page.
  3. The make group page shows a form for group name, description and profile image.
  4. The user fills out the form and clicks the Create group button.
  5. The group of which king is the user is created and the user is redirected to the group detail page of the group.
* ❗ Exception:
  1. The user has signed in as a guest.
  2. The user does not fill out the group name.
  3. The group name already exists.
* 🧪 Acceptance Test:
  1. **Given** the user has signed in not as a guest                                                             **When** the user fills out the group name, description, and profile image as “Example”, “This is example”, “example.jpg”					**Then** the new group should be created and the user should be redirected to the group detail page which shows as follows - group name : “Example”, description : “This is example”, profile image : “example.jpg”.
### Story #12-2: Modify Profile
* 🏁 Feature: Modify Profile of the group
* 🎭 Actors: SNU students
* ❔ Precondition: User has signed in and is a member of the group
* ⚡ Trigger: User clicks the Setting button in the group detail page of the group or clicks the Profile tab in the group setting page.
* ⏯️ Scenario:
  1. The user clicks the Setting button in the group detail page of the group or clicks the Profile tab in the group setting page.
  2. The Profile tab of the group setting page shows current group name, description and profile image.
  3. The user modifies some details of the group and clicks the Complete button.
  4. The modification is saved.
* ❗ Exception:
  1. The user leaves blank in the group name. 
* 🧪 Acceptance Test: 
  1. **Given** the user who is a member of the group “Zero” of which description is “This is zero”, and profile image is “Zero.jpg”					**When** the user modifies the group name to “One”, description to “This is one”, and profile image to “One.jpg”		 					**Then** the details of the group is modified as follows - name : “One”, description : “This is one”, profile image : “One.jpg”
### Story #12-3: Accept/Reject join application
* 🏁 Feature: Accept or reject “join application”
* 🎭 Actors: SNU students
* ❔ Precondition: User is an administrator of the group
* ⚡ Trigger: User clicks the Manage members tab in the group setting page.
* ⏯️ Scenario:
  1. The user clicks the Manage members tab in the group setting page.
  2. The Manage members tab of the group setting page shows the list of join applications which consists of user name, email, department, accept button, reject button. It also shows the list of members which consists of user name, email, department, Administrator button, expel button.
  3. The user clicks “accept” button of a join application.
  4. The corresponding user of the join application becomes a member of the group.
  5. The user clicks “reject” button of a join application.
  6. The join application is rejected.
* 🧪 Acceptance Test: 
  1. **Given** the user who is an administrator of the group which has two join applications from `Park Jisung` and `Son Heungmin`				**When** the user clicks “accept” button for `Park Jisung` and “reject” button for `Son Heungmin`				 					**Then** only `Park Jisung` should become a member of the group.
### Story #12-4: Authorization for administrator
* 🏁 Feature: Make members administrators
* 🎭 Actors: SNU students
* ❔ Precondition: User is a king of the group.
* ⚡ Trigger: User clicks the Manage members tab in the group setting page
* ⏯️ Scenario:
  1. The user clicks the Manage members tab in the group setting page.
  2. The Manage members tab of the group setting page shows the list of join applications which consists of user name, email, department, accept button, reject button. It also shows the list of members which consists of user name, email, department, Administrator button, expel button.
  3. The user clicks “Administrator” button of a member who is not an administrator.
  4. The corresponding user becomes an administrator.
  5. The user clicks “Administrator” button of a member who is an administrator.
  6. The corresponding user is not an administrator anymore.
* 🧪 Acceptance Test: 
  1. **Given** the user who is a king of the group "Zero” of which members includes an administrator `Park Jisung` and a normal member `Son Heungmin`	**When** the user clicks “administrator” buttons of both members		**Then** `Park Jisung` should be a normal member and `Son Heungmin` should be an administrator of the group.
### Story #12-5: Change privacy
* 🏁 Feature: Change privacy settings
* 🎭 Actors: SNU students
* ❔ Precondition: User is an administrator of the group
* ⚡ Trigger: User clicks the Privacy tab in the group setting page
* ⏯️ Scenario:
  1. The user clicks the Privacy tab in the group setting page.
  2. The Privacy tab of the group setting page shows a dropdown menu for “Who can see group members”.
  3. The user changes the privacy setting.
  4. The change is saved.
* 🧪 Acceptance Test: 
  1. **Given** the user `Park Jisung` who is an administrator of the group “Zero”, and the user `Son Heungmin` who is not a member of the group “Zero”		 **When** `Park Jisung` changes the privacy setting to “Only members”		**Then** `Park Jisung` should be able to see the members of the group and `Son Heungmin` should not be able to see the members of the group.
### Story #13: Report Page
* 🏁 Feature: Report an event or a group
* 🎭 Actors: SNU students
* ❔ Precondition: User has signed in
* ⚡ Trigger: User clicks “report” button of the event or the group.
* ⏯️ Scenario:
  1. The user clicks “report” button of the event or the group.
  2. The report modal window shows report target and a form for reason for reporting.
  3. The user fills out the form and clicks “report” button.
  4. The report is sent to an administrator of Almanac.
* ❗ Exception:
  1. The user leaves blank in the reason for reporting.
* 🧪 Acceptance Test: 
  1. **Given** the user who has signed in 						**When** the user fills out the form of report and clicks “report” button		**Then** the report should be sent to an administrator of Almanac.

## User Interface Requirements
### Pages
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

### Page-changing Elements
* Multi page elements (1-100)
* Single page elements (101-)

| No | Name | Destination |
| --- | --- | --- |
| 1 | go-about-button | 11.1 |
| 2 | go-privacy-button | 12.1 |
| 3 | go-terms-button | 13.1 |
| 101 | go-reset-password-button | 1.2 |
| 102 | go-sign-in-as-guest-button | 1.3 |
| 103 | sign-in-button | 2.1 |
| 104 | sign-in-as-guest-button | 2.1 |
| 105 | go-terms-text-button | 13.1 |
| 106 | sign-up-button | 2.1 |
| 4 | go-public-calendar-button | 3.1 |
| 5 | go-private-calendar-button | 5.1 |
| 6 | go-group-search-button | 6.1 |
| 7 | go-my-button | 2.1 |
| 8 | log-out-button | 1.1 |
| 107 | go-my-profile-set-button | 2.2 |
| 9 | go-back-my-button | 2.1 |
| 10 | go-my-profile-button | 2.2 |
| 11 | go-my-change-password-button | 2.3 |
| 12 | go-my-preference-button | 2.4 |
| 13 | go-public-calendar-calendar-view-button | 3.1 |
| 14 | go-public-calendar-list-view-button | 3.2 |
| 15 | go-details-create-button | 4.2 |
| 16 | go-details-button | 4.1 |
| 108 | go-back-calendar-button | 3.1/3.2/5.1/5.2 |
| 109 | go-details-modify-button | 4.2 |
| 110 | go-back-details-button | 4.1 |
| 111 | edit-event-button | 4.1 |
| 112 | go-back-calendar-button2 | 3.1/3.2/5.1/5.2 |
| 113 | create-event-button | 4.1 |
| 17 | go-private-calendar-calendar-view-button | 5.1 |
| 18 | go-private-calendar-list-view-button | 5.2 |
| 114 | go-create-group-button | 8.1 |
| 115 | go-group-details-button | 7.1 |
| 116 | go-group-setting-modify-profile-button | 9.1 |
| 117 | create-group-button | 7.1 |
| 19 | go-back-group-details-button | 7.1 |
| 20 | go-group-setting-modify-profile-button | 9.1 |
| 21 | go-group-setting-manage-members-button | 9.2 |
| 22 | go-group-setting-privacy-button | 9.3 |

### Relation of Pages
| Page | Page-changing Elements |
| --- | --- |
| 1.1 | 1, 2, 3, 101, 102, 103 |
| 1.2 | 1, 2, 3 |
| 1.3 | 1, 2, 3, 104 |
| 1.4 | 1, 2, 3, 105, 106 |
| 2.1 | 1, 2, 3, 4, 5, 6, 7, 8, 107 |
| 2.2 | 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12 |
| 2.3 | 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12 |
| 2.4 | 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12 |
| 3.1 | 1, 2, 3, 4, 5, 6, 7, 8, 13, 14, 15, 16 |
| 3.2 | 1, 2, 3, 4, 5, 6, 7, 8, 13, 14, 15, 16 |
| 4.1 | 1, 2, 3, 4, 5, 6, 7, 8, 108, 109 |
| 4.2 | 1, 2, 3, 4, 5, 6, 7, 8, 110, 111 |
| 4.3 | 1, 2, 3, 4, 5, 6, 7, 8, 112, 113 |
| 5.1 | 1, 2, 3, 4, 5, 6, 7, 8, 15, 16, 17, 18 |
| 5.2 | 1, 2, 3, 4, 5, 6, 7, 8, 15, 16, 17, 18 |
| 6.1 | 1, 2, 3, 4, 5, 6, 7, 8, 114, 115 |
| 7.1 | 1, 2, 3, 4, 5, 6, 7, 8, 116 |
| 8.1 | 1, 2, 3, 4, 5, 6, 7, 8, 117 |
| 9.1 | 1, 2, 3, 4, 5, 6, 7, 8, 19, 20, 21, 22 |
| 9.2 | 1, 2, 3, 4, 5, 6, 7, 8, 19, 20, 21, 22 |
| 9.3 | 1, 2, 3, 4, 5, 6, 7, 8, 19, 20, 21, 22 |
| 11.1 | 1, 2, 3 |
| 12.1 | 1, 2, 3 |
| 13.1 | 1, 2, 3 |

### Page Designs
* **1.1** Home Page
![Home Page](https://github.com/swsnu/swpp2020-team2/blob/master/doc/images/1.1%20home.jpg)
![Home Page](https://github.com/swsnu/swpp2020-team2/blob/master/doc/images/1.2%20sign%20up%20-%20valid.jpg)
![Home Page](https://github.com/swsnu/swpp2020-team2/blob/master/doc/images/1.3%20sign%20up%20-%20invalid.jpg)
* **1.2** Reset Password Page
![Reset Password Page](https://github.com/swsnu/swpp2020-team2/blob/master/doc/images/1.4%20reset%20password%20-%20valid.jpg)
![Reset Password Page](https://github.com/swsnu/swpp2020-team2/blob/master/doc/images/1.5%20reset%20password%20-%20invalid.jpg)
* **1.3** Sign in as Guest Page
![Sign in as Guest Page](https://github.com/swsnu/swpp2020-team2/blob/master/doc/images/1.6%20sign%20in%20as%20a%20guest.jpg)
* **1.4** Sign up Page
![Sign up Page](https://github.com/swsnu/swpp2020-team2/blob/master/doc/images/2.%20sign%20up.jpg)
* **2.1** My Page
![My Page](https://github.com/swsnu/swpp2020-team2/blob/master/doc/images/3.1%20my%20page.jpg)
* **2.2** My Profile Page
![My Profile Page](https://github.com/swsnu/swpp2020-team2/blob/master/doc/images/3.2%20setting%20-%20profile.jpg)
* **2.3** My Change password Page
![My Change password Page](https://github.com/swsnu/swpp2020-team2/blob/master/doc/images/3.3%20setting%20-%20change%20password.jpg)
* **2.4** My Preference Page
![My Preference Page](https://github.com/swsnu/swpp2020-team2/blob/master/doc/images/3.4%20setting%20-%20preference.jpg)
* **3.1** Public Calendar Calendar View Page
![Public Calendar Calendar View Page](https://github.com/swsnu/swpp2020-team2/blob/master/doc/images/4.1%20public%20calendar%20-%20main.jpg)
  * **3.1.1** Day Modal Window ❗
![Day Modal Window](https://github.com/swsnu/swpp2020-team2/blob/master/doc/images/4.2%20public%20calendar%20-%20day.jpg)
* **3.2** Public Calendar List View Page
![Public Calendar List View Page](https://github.com/swsnu/swpp2020-team2/blob/master/doc/images/4.3%20public%20calendar%20-%20list.jpg)
* **4.1** Details Page
![Details Page](https://github.com/swsnu/swpp2020-team2/blob/master/doc/images/4.4%20public%20calendar%20-%20detail1.jpg)
![Details Page](https://github.com/swsnu/swpp2020-team2/blob/master/doc/images/4.5%20public%20calendar%20-%20detail2.jpg)
* **4.2** Details Modify Page
![Details Modify Page](https://github.com/swsnu/swpp2020-team2/blob/master/doc/images/4.6%20public%20calendar%20-%20edit%20event.jpg)
* **4.3** Details Create Page
![Details Create Page](https://github.com/swsnu/swpp2020-team2/blob/master/doc/images/4.7%20public%20calendar%20-%20create%20event.jpg)
* **5.1** Private Calendar Calendar View Page
![Private Calendar Calendar View Page](https://github.com/swsnu/swpp2020-team2/blob/master/doc/images/5.1%20private%20calendar%20-%20main.jpg)
* **5.2** Private Calendar List View Page
![Private Calendar List View Page](https://github.com/swsnu/swpp2020-team2/blob/master/doc/images/5.3%20private%20calendar%20-%20list.jpg)
* **6.1** Group Search Page
![Group Search Page View Groups](https://github.com/swsnu/swpp2020-team2/blob/master/doc/images/6.1%20group%20-%20home.jpg)
![Group Search Page Search Groups](https://github.com/swsnu/swpp2020-team2/blob/master/doc/images/6.2%20group%20-%20search.jpg)
* **7.1** Group Details Page
![Group Details Page](https://github.com/swsnu/swpp2020-team2/blob/master/doc/images/6.3%20group%20-%20detail1.jpg)
![Group Details Page](https://github.com/swsnu/swpp2020-team2/blob/master/doc/images/6.4%20group%20-%20detail2.jpg)
* **8.1** Create Group Page
![Create Group Page](https://github.com/swsnu/swpp2020-team2/blob/master/doc/images/6.8%20create%20group.jpg)
* **9.1** Group Setting Modify Profile Page
![Group Setting Modify Profile Page](https://github.com/swsnu/swpp2020-team2/blob/master/doc/images/6.5%20group%20setting%20-%20profile.jpg)
* **9.2** Group Setting Manage Members Page
![Group Setting Manage Members Page](https://github.com/swsnu/swpp2020-team2/blob/master/doc/images/6.6%20group%20setting%20-%20manage%20members.jpg)
* **9.3** Group Setting Privacy Page
![Group Setting Privacy Page](https://github.com/swsnu/swpp2020-team2/blob/master/doc/images/6.7%20group%20setting%20-%20privacy.jpg)
  * **10.1.1** Report Modal Window ❗
![Report Modal Window](https://github.com/swsnu/swpp2020-team2/blob/master/doc/images/7.1%20report%20event.jpg)
![Report Modal Window](https://github.com/swsnu/swpp2020-team2/blob/master/doc/images/7.2%20report%20group.jpg)
* **11.1** About Page
![About Page](https://github.com/swsnu/swpp2020-team2/blob/master/doc/images/8.1%20About.jpg)
* **12.1** Privacy Page
![Privacy Page](https://github.com/swsnu/swpp2020-team2/blob/master/doc/images/8.2%20Privacy.jpg)
* **13.1** Terms Page
![Terms Page](https://github.com/swsnu/swpp2020-team2/blob/master/doc/images/8.3%20Terms.jpg)
