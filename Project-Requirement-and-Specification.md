# Almanac
Project Requirement and Specification Document

2020/10/15 version 1.0

## Project Abstract
Almanac integrates all types of student-hosting events, posted to the page by groups. Almanac consists of three tabs, the highest logical divisions: public calendar, private calendar and group. Any university member can make an Almanac account using email, and access to the according university’s public calendar. The registered events are classified in 8 categories, such as performance, market, competition or seminar. Public calendar has two view styles, calendar view and list view. In calendar view, each event is expressed as a colored icon of categories on its date. In list view, the events are displayed as a list.  The events can be filtered or sorted by the options chosen by the user. They can access the detail pages of events, containing title, group, place and contents, by clicking the date and the event sequentially. Also, on the right side, events of the week are displayed in order of popularity. One can like an event or bring an event to one’s private calendar. Users as hosts can organize groups, such as clubs and student councils, in order to post events. Users as observers can like groups and notice hosting events in group pages. Almanac has a recommendation system for suggesting groups or events to users.

## Document Revision History

> Rev. 1.0 2020-10-15 - initial version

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
### Story #1: Sign up
Feature: Sign up (make a new account)
Actors: SNU students
Precondition: User has not created an account with the university email
Trigger: User accesses the main page
Scenario:
The main page shows a form for university and email.
A user chooses a university from a dropdown menu, writes the university email address and clicks a sign up button.
The page shows a text, “The link for signing up is sent to your email”. The user gets verification mail through his/her email.
The user clicks a link in the mail which redirects to sign up page.
The sign up page shows a form for ID, password, password confirmation, name, and department and a link to terms of service.
The user fills out the forms and clicks the submit button.
The user becomes logged in and is redirected to the public calendar page.
Exception:
The user does not choose a university.
The email has a different domain compared to the chosen university.
The email does not exist. 
The user puts an already existing ID.
The user does not fill all forms in the sign up page.
Values in Password and Password confirmation are different.
Acceptance Test:
Given the user has chosen “Seoul National University” and written “example@snu.ac.kr” in an email address form 				When the user clicks sign up button			         			Then the user should see “The link for signing up is sent to your email” and the mail which contains the sign up link should be sent to “example@snu.ac.kr”.
Given the user has given ID not already taken, same password to password and password confirmation, name, department to create an account		 When the user clicks a submit button 						Then the account with given information(ID, password, name, department) should be created and the user should be logged in and redirected to the public calendar page.
### Story #2: Sign in
Feature: Sign in
Actors: SNU students
Precondition: User who has an account has not signed in yet
Trigger: User accesses the main page
Scenario:
The main page shows a form for ID and password.
The user fills out ID and password and clicks the sign in button. 
The user becomes logged in and is redirected to the public calendar page.
Exception:
There is no user matching the provided ID and password.
The user does not fill ID or password.
Acceptance Test:
Given the user has created an account of which ID is “exampleid”, password is “examplepw” and filled out the form (“exampleid” and “examplepw” respectively)										When the user clicks sign in button			         			Then the user should be logged in with the corresponding account and redirected to the public calendar page.
### Story #3: Change password when forgotten
Feature: Change password when the user forgets his/her own password
Actors: SNU students
Precondition: User who has an account has not signed in yet
Trigger: User clicks “Forgot Password?” link in the main page
Scenario:
The reset password page shows a form for ID and email.
The user fills out the form and clicks the submit button.
The email which contains the temporary new password is sent to the email.
Exception:
There is no user matching the provided ID and email.
The user does not fill ID or email.
Acceptance Test:
Given the user has not logged in yet						When the user clicks “Forgot Password?” link in the main page 		Then the user should be redirected to reset password page.
Given the user has created an account of which ID is “exampleid” and email is “example@snu.ac.kr” and filled out the form (“exampleid” and “example@snu.ac.kr” respectively) in the reset password page		When the user clicks the submit button 						Then the mail that contains temporary new password should be sent to “example@snu.ac.kr”
### Story #4: Sign in as guest
Feature: Sign in as guest
Actors: Anyone interested in university events
Precondition: User has not signed in yet
Trigger: User clicks “Sign in as guest” link in the main page.
Scenario:
The sign in as a guest page shows a dropdown menu for university.
The user chooses a university and clicks the sign in button. 
The user becomes logged in as a guest and is redirected to the public calendar page of the chosen university.
Exception:
The user does not choose a university.
Acceptance Test:
Given the user has not been signed in yet					When the user clicks sign in as a guest button			         	         Then the user should be redirected to the sign in as a guest page.
Given the user choose SNU from dropdown menu 				When the user clicks sign in button 						Then the user should be logged in as a guest and redirected to the public calendar page
### Story #5: Log out
Feature: Log out
Actors: SNU students
Precondition: User has signed in
Trigger: User clicks “Log out” button from the profile menu
Scenario:
The user is logged out and redirected to the main page.
Acceptance Test:
Given the user has signed in 							When the user clicks “Log out” button						 then the user is logged out and redirected to the main page.
### Story #6: My Page
### Story #6-1: See My Page
Feature: See My page
Actors: SNU students
Precondition: User has signed in
Trigger: User clicks “My page” button from the profile menu
Scenario:
My page shows three tabs, Profile, Change password, Preference. As “Profile” is chosen as default, my page shows name, ID, university, department, and email.
The user clicks a Change password tab.
My page shows a form for current password, new password, confirm new password.
The user clicks a Preferences tab.
My page shows a dropdown menu for language and buttons for background color.
The user clicks a Profile tab.
My page shows name, ID, university, department, and email (again).
Acceptance Test:
Given the user has signed in 							When the user clicks “My page” button from the profile menu 		Then the user should be redirected to my page and “Profile” should be chosen as default.
Given the user has signed in 							When the user clicks a Profile tab in my page	 				Then my page should display name, ID, university, department, and email.
Given the user has signed in 							When the user clicks a Change password tab in my page	 		Then my page should display a form for current password, new password, confirm new password.
Given the user has signed in 							When the user clicks a Preference tab in my page		 		Then my page should display a dropdown menu for language and buttons for background color.
### Story #6-2: Modify Profile
Feature: Modify Profile
Actors: SNU students
Precondition: User has signed in
Trigger: User clicks “My page” button from the profile menu or clicks “Profile” tab from My page
Scenario:
The user modifies name or department, or profile image by clicking the pencil icon and choosing a new image.
The user clicks the “Complete” button.
The modification is saved.
Exception:
The user leaves blank in name.
Acceptance Test:
Given the user has signed in 							When the user modify name from “Son Heungmin” to “Park Jisung” and clicks the “Complete” button 								Then the user’s name should become “Park Jisung” 	
Given the user has signed in 							When the user modify profile image from an apple image to an orange image and clicks the “Complete” button 							Then the user’s profile image should become an orange image.	
Given the user has signed in 							When the user modify department from Computer Science and Engineering to Mathematical Sciences and clicks the “Complete” button 			Then the user’s department should become Mathematical Sciences.
### Story #6-3: Change password
Feature: Change password
Actors: SNU students
Precondition: User has signed in and is in the My page
Trigger: User clicks “Change password” tab from My page
Scenario:
The page shows a form for the current password, new password, and confirm new password.
The user fills the current password to the current password box and new password to both the new password and the confirm new password box.
The user clicks the “Complete” button.
The modification is saved.
Exception:
The current password is not correct.
New password or New password confirmation is blank.
Values in New password and New password confirmation are different.
Values in Current password and New password are same.
Acceptance Test:
Given the user whose password is “examplepw” has signed in 		When the user fills out the form in Change Password tab (“examplepw”, “examplepw2”, “examplepw2” respectively)					Then the user’s password should become “examplepw2”.
### Story #6-4: Change Preferences
Feature: Change preferences
Actors: SNU students
Precondition: User has signed in and is in the My page
Trigger: User clicks “Preference” tab from My page
Scenario:
The page shows a form for language and background color.
The user chooses language from a dropdown menu.
The user chooses a background color.
The user clicks the “Complete” button.
The modification is saved.
Acceptance Test:
Given the user whose language is Korean and background color is white has signed in 										When the user chooses language as English and background color as green Then the user’s language should become English and background color should become green.
### Story #7: Public Calendar Page
### Story #7-1: Change view in Public Calendar 
Feature: Change view in Public Calendar
Actors: SNU students
Precondition: User has signed in and is in the public calendar page
Trigger: User signs in or clicks public calendar tab
Scenario:
The public calendar page shows “options” on the left, calendar in the middle and “Events of the Week” on the right.
The user clicks “Calendar” button in the View menu on the left.
The public calendar page shows events in Calendar view.
The user clicks “List” button in the View menu on the left.
The public calendar page shows events in List view. like bring
Acceptance Test:
Given the user is in Calendar view                                                               When the user clicks the List view                                                                Then the user should see the List view of the public calendar
Given the user is in List view 	                                                              When the user clicks the Calendar view                                                                Then the user should see the Calendar view of the public calendar
### Story #7-2: Change month in Public Calendar 
Feature: Change month in Public Calendar
Actors: SNU students
Precondition: User has signed in and is in the Calendar view of the public calendar page
Trigger: User signs in or clicks public calendar tab
Scenario:
The user clicks the next month button.
The public calendar shows the events of the next month.
The user clicks the previous month button.
The public calendar shows the events of the previous month.
The user clicks the year number.
The public calendar shows the year box.
The user changes year in the year box.
The public calendar shows the events of the corresponding year and month.
The user clicks the month number.
The public calendar shows the month box.
The user changes month in the month box.
The public calendar shows the events of the corresponding year and month.
Acceptance Test:
Given the user is in Calendar view which shows September, 2020                                                            When the user clicks the next month button                                                                Then the user should see the events of October, 2020.
Given the user is in Calendar view which shows September, 2020 	                                                              When the user clicks the previous month button                                                                Then the user should see the events of August, 2020.
Given the user is in Calendar view which shows September, 2020 	                                                              When the user clicks the year box and changes year to 2018                                                               Then the user should see the events of September, 2018.
Given the user is in Calendar view which shows September, 2020 	                                                              When the user clicks the month box and changes month to January                                                               Then the user should see the events of January, 2020.
### Story #7-3: Filtering in Public Calendar
Feature: Filter in Public Calendar
Actors: SNU students
Precondition: User has signed in and is in the Public Calendar page.
Trigger: User signs in or clicks public calendar tab.
Scenario:
The user writes single or multiple words for Including.
The public calendar filters the events of which details include the words in Including form.
The user selects several tags such as “춤” or “그림”. Tags include classification tags such as “공연”, “전시회” or “일일호프”.
The public calendar filters the events of which tags include every selected tag.
The user selects single or multiple group options for Group.
The public calendar shows only the events matching with the conditions. If the user selects “like”, it should show only the events from the group he/she liked.
The user selects the “like” option for Event.
The public calendar shows only the events the user liked.
The user clicks the “List” button in the View menu on the left.
The public calendar page shows events in List view.
The user selects date range for filtering options.
The public calendar shows only the events in the corresponding date range.
Acceptance Test:
Given two events whose details are respectively “Hi apple”, and “Hi orange” When the user writes “apple” in Including form 					Then only the former event should be displayed.
Given two events whose details are respectively “Hi apple”, and “Hi orange” When the user writes “Hi” and ”apple” in Including form 			Then only the former event should be displayed.
Given three events A, B, C whose details are respectively “High fidelity”, “Photograph Internet” and “Highlight dance”                                                                    When the user writes “Hi” in Including form 		                       	Then only events A and C should be displayed.
Given an event whose only tags are “그림”, “전시회”, and the other event whose only tags are “와플”, “장터”                                                                                                         When the user selects “그림” in tags form 					Then only the former event should be displayed.
Given an event whose only tags are “그림”, “전시회”, and the other event whose only tags are “그림”, “장터”                                                                                                         When the user selects “그림” and “전시회" in tags form 		              	Then only the former event should be displayed.
Given the user liked the group “Zero” but not “UPnL” and two events are respectively from “Zero” and “UPnL” 						When the user selected “like” option in Group form 				Then only the former event should be displayed.
Given the user is a member of “Zero” but not of “UPnL” and two events are respectively from “Zero” and “UPnL” 						When the user selected “my” option in Group form 				Then only the former event should be displayed.
Given the user who has liked event A, not B                                                    When the user selected “like” in event filter options 				Then only event A should be displayed.
Given the user is in the List view and two events have dates respectively 21st September 2020, 30th September 2020                                                     When the user selected the date range from 20th September 2020, to 25th September 2020									Then only the former event should be displayed.
### Story #7-4: Sorting in Public Calendar 
Feature: Sort in Public Calendar
Actors: SNU students
Precondition: User has signed in and is in the Public Calendar page.
Trigger: User clicks List button in the public calendar page.
Scenario:
When no option is selected, all the events (of the month if in the calendar view) are displayed in the public calendar.
The user selects “recent first” from a dropdown menu for sorting options.
The events should be sorted by the date.
The user selects “most liked first” from a dropdown menu for sorting options.
The events should be sorted by the like count.
The user selects “most brought first” from a dropdown menu for sorting options.
The events should be sorted by the bring count.
The user selects “AI recommendation” from a dropdown menu for sorting options.
The events should be sorted by AI recommendation.
Acceptance Test:
Given three events A, B, C, whose dates are respectively 21st September 2020, 30th September 2020, 12th September 2020                                         When the user selects “recent first” for sorting options                                      Then the events should be displayed in order as follows B, A, C.
Given three events A, B, C, whose like counts are respectively 100, 5, 20                                         When the user selects “most liked first” for sorting options                                      Then the events should be displayed in order as follows A, C, B.
Given three events A, B, C, which were brought by respectively 10, 20, 30 users                                                                                                           When the user selects “most brought first” for sorting options                                      Then the events should be displayed in order as follows C, B, A.
Given the user has liked only the events whose tags includes “공연”, and an event whose only tag is “공연”, and the other event whose only tag is “장터”                                       When the user selects “AI recommendation” for sorting options                                      Then the former event should have higher possibility to come first.
### Story #7-5: Date in Public Calendar
Feature: Shows all events in a specific date in Public Calendar
Actors: SNU students
Precondition: User has signed in and is in the Calendar view of the Public Calendar tab.
Trigger: User clicks a date in the calendar view of the public calendar page.
Scenario:
The modal window shows the list of events of the chosen date maintaining filtering and sorting options. Each event has buttons for like/unlike, bring/unbring and report. Like and bring buttons have numbers to show how many liked/brought the events.
The user, who has not liked the event, clicks “like” button of the event.
The user’s like is saved and the like count of the event increases by one.
The user, who has liked the event, clicks “unlike” button of the event.
The user’s unlike is saved and the like count of the event decreases by one.
The user, who has not brought the event, clicks “bring” button of the event.
The bring count of the event increases by one and the event is brought to the user’s private calendar.
The user, who has brought the event, clicks “unbring” button of the event.
The bring count of the event decreases by one and the bringing of the event is cancelled in the user’s private calendar.
Acceptance Test: 
Given the filtering options of which selected tag is “공연”, two events on 12th September, A and B, whose only tags are respectively “공연” and “장터”	When the user clicks the date 12th September 					Then only A should be displayed.
Given an event whose like count is 3, and the user who has not liked the event yet                                            						When the user clicks “like” button of the event 					Then the user’s like should be saved and the like count of the event should be 4.
Given an event whose like count is 4, and the user who has liked the event When the user clicks “unlike” button of the event 				Then the user’s unlike should be saved and the like count of the event should be 3.
Given an event whose bring count is 6, and the user who has not brought the event 						               				When the user clicks “bring” button of the event 				Then the user’s bring should be saved and the bring count of the event should be 7.
Given an event whose bring count is 7, and the user who has brought the event 											When the user clicks “unbring” button of the event 				Then the user’s unbring should be saved and the bring count of the event should be 6.


## User Interface Requirements