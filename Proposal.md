# Almanac

## Target customer
	University students who are interested in student-hosting events
	Event organizers who want to post their events

## Description
### What is Almanac?
Our service, "Almanac," integrates all types of student-hosting events, posted by groups of students. They are displayed on the public calendar. A student, the user, gets information and recommendations about the events. One can bring an event to one’s private calendar, or subscribe to groups such as university clubs and bring events at once.

### What problem would Almanac solve?
Currently, student-hosting events in the university are announced on the official website or a group chat room of each department. These are shared only through the ear of acquaintances or SNS services such as Facebook or Everytime(에브리타임). As a result, even if there is an event that one is interested in, such as festivals, club performances, exhibitions, ‘Jangteo(장터),’ and ‘Ililhof(일일호프),’ one does not know unless one has acquaintances around one. In the case of ‘Soodojeon(수도전),’ the festival held with Hanyang University, many Seoul National University students complained that they were not able to participate because they did not know when it would be held. These imbalance of information problems should be resolved.

As mentioned above, existing services include ‘KakaoTalk’, ‘Facebook’, and ‘Everytime’, which are the media that deliver events to students. The following analysis table compares features of the aforementioned services.

_(table was here)_

Because of the need to gather information on these student-hosting events in one place, we would like to provide a university calendar service. Almanac, which shows the schedule of the student-hosting events, is expected to make the events more successful by facilitating students to participate in the events. Additionally, based on events in which one is interested a lot, Almanac suggests the events which one would like to participate in, through machine learning. Moreover, for there is an overwhelming amount of information about events, students suffer from looking for interesting events. We hope that such struggles would be reduced through recommendation services by application of machine learning.

## Functionality
### How does Almanac work?
Almanac consists of three tabs which are the highest logical divisions: public calendar, private calendar and group.

The central part of Almanac is the public calendar, one large calendar which contains all posted events, accessed by anyone. There are two modes to see events: calendar view and list view. The calendar view is suitable for viewing events by date, and the list view is suitable for listing, filtering and sorting events as desired. In both views, there are multiple types of options for filtering and sorting to enable organization of events more focused on interests. For instance, users can show only events of special tags or of specific departments. They can also sort the events by number of likes. Bringing events to a private calendar is possible from both views.

In calendar view, all events are displayed in simplified formats on the calendar according to the date they are held. When one clicks on a specific day, the list of the events on the day are displayed with information. One can be furthermore directed to the details, the page with precise description as one clicks on a specific event. Therefore, users can browse all student-hosting events through the calendar view.
In list view, all events are displayed in the form of list. The most relevant events to the user are selected by options and shown at the top of the list.

Each account has its own private calendar, a personalized calendar with similar features to the public calendar. Users can bring events of interest to their private calendars from the public calendar. Only users with accounts have their own private calendars that display their chosen events.
Group is a collection of users belonging to a real organization in university. A user can create a group after the user provides personal information such as phone numbers. Users can join the group through acceptance of the request for authorization. Only group members have the authority to post events as representatives of the group. Each group has its own calendar containing only its events.

Groups can post events with descriptions on the website. The description should necessarily contain formatted information such as host, date and time. The posted event will automatically mount on the public calendar and its own calendar at the corresponding date and time.

Group-list page contains three categorized lists of groups, ones which the user joined, ones which the user subscribed to, and other groups. There is a search bar on top of the page queried by a group name. When the user clicks on a group, the corresponding group page pops up. Also, there are two buttons at the bottom in each of the group components, which are for subscription and request for authorization.

Group page shows the profile, members of the group, and the group calendar. Also, there is a management page for those who have a management permission. On that page, the managers can handle requests for authorization of new users, expel members from the group, post or delete events on the calendar, etc.

### Detailed features of Almanac
Like: Almanac has a ‘Like’ feature to indicate the number of students who are interested in an event. The detailed function is straightforward. Users can ‘Like’ events that they are interested in, and groups that posted the event can check how many students are interested in the event. This feature is needed because users can express their interest without actually adding events to their calendars.

Subscribe: Users can subscribe to a group that they are interested in. A group is possibly a user's club or department, or just a group of interest. When one subscribes to a group, events from that group are shown first. Similar to the ‘Like’ feature, groups can see the users’ interests in them.
Report: Users can report malicious events, accounts, or groups to an administrator. Then, the administrator checks the reports and takes actions such as ban.

Tag: Events have some tags to describe them. For example, tags can be type of events, such as performance, ‘Sogaeje,’ ‘Jangteo,’ ‘Ililhof,’ festival, etc. Tags will make users easier to search events that they are interested in.

ML features: Since we can find users’ interests by ‘Like’ or Subscribe, we can recommend new events or groups that users might be interested in. This can also be used for listing events that users would like first. It is also possible to analyze an event description and automatically generate appropriate tags.

## Testing & Demo
### How will Almanac be tested?
Account Test: Since Almanac only accepts accounts based on university email (in this case, SNU mail), we will test whether the accounts are well constructed using the email of members of our team. We will verify that the account can only be generated via valid SNU emails. We will check the deletion and re-register functions.

Authorization Test: All features except the public calendar are not accessible if a user is not logged in to account.
Events handling Test: We will test posting and deleting events, searching events with filtering, and bringing events from the public calendar to one’s private calendar. Also we will measure how much time the service requires to reflect events properly when many accounts simultaneously write events to the board. To do that, we will make accounts which imitate the actions of general students. 

Calendar mode Test: Calendars have two modes to view. We will test whether the mode switches between calendar view and list view as the ‘change mode’ button is clicked.

Group Test : We will check whether only group members can post events as representatives of the group. We will check whether only managers of a group can expel a member or handle requests for authorization.

Recommendation Test : Accounts will be given virtual interests and brought appropriate events accordingly. We will then observe if the recommendation system works in a well-behaved manner. We will verify the behavior of the options in the public calendar, such as a personalization based on one’s interest or department. 

### How will Almanac be demonstrated?
Some accounts will be registered prior to the demonstration. An account will be additionally authenticated and generated using a SNU mail.
Switching to another account which already brought some events from the public calendar, the ordering events in the list view will be presented. Some filtering options will be demonstrated.

The private calendar of the account will be shown to prove that bringing and removing events are reflected accurately.
We will verify the recommendation system by checking that each user has different suggested events and groups.
