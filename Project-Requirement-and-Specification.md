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
This section will include the specification for your project in the form of user stories. For each user story, you should have at least a Feature and one or more Scenarios, each of which can have one or more Acceptance Tests. Acceptance Tests list one or more acceptance tests with concrete values for the parameters, and concrete assertions that you will make to verify the postconditions. Each user story should also have a field called "Sprint" where you specify in which sprint you implemented or plan to implement this feature. You should list only the user stories for the previous sprints and those for the current sprint.
At the end of this section you should maintain a bullet list of user stories that you plan to get to in future sprints, with only minimal detail for each such story. We expect that in future sprints some of these items will be promoted to full fledged user stories. (Must include in the first version, and must be expanded for future sprints)

## User Interface Requirements
Describes any customer user interface requirements including graphical user interface requirements. Here you should have sketches or mockups for the main parts of the interface. To save time you may want to use scanned drawings of interface mockups here, instead of Photoshop drawings.

Just like for the User Stories section, you need to list here only the parts of the user interface that are applicable to the previous sprints and the current one. (Must include in the first version, and must be expanded for future sprints)