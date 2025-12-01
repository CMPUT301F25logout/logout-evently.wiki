# October 10
- Discussed overall design of the app
- Three views/activities: End User (Entrant), Organizer, Admin
- Entrant activity
  - View/filter/sort events
  - Click on event to show event page with details
  - Enroll into event from aforementioned page
  - View previously joined events
  - View events for which user was selected for
  - View events attended
  - Accept/decline selection
- Organizer activity
  - Create events
  - Edit event picture
  - View entrants enrolled into events
  - View entrants selected
  - View entrants who cancelled
- Admin activity (to be discussed later)
- Authentication activity/page for signup login (first page a user sees if never logged in)
- Edit profile page
- Authentication may use local storage to persist session

<img width="680" height="560" alt="image" src="https://github.com/user-attachments/assets/f61de4b5-1d51-4113-98d1-d00d6a973b9e" />

# October 14

Here are the questions asked by everyone:

There is a requirement for the organizer where the organizer wants to export a file of entrants in CSV format. Is that the people who did not cancel after the event deadline, or did not attend.    (User acceptance/declining deadline)             (Confirm if the selected attendee has to give a yes or no to the event, will the event have to reselect winners if people say no)
A: It’s the final list of people that have been enrolled in the event, this means after people who have said no have been reselected so that everybody that has been selected has said yes (Whether or not there is a deadline is up to us)

How to break up the issues so that it includes the user stories
A: Might want to implement it as ‘Parent Issue’ which addresses a user story and ‘Sub Issue’ which shows how we would implement the parent issue 

Can All Users be admins or how exactly do we separate Admins from users?
A: You can implement it as if there exists specific logins/users that are Admin 
 
If a user says no to the attendance of an event what should happen?
A: It should remove the declining user from the event list and resample from the pool only 1 selection/user and send the invite to them AND the new user gets an invitation that they HAVE to accept to enroll into the event before a deadline
 
What type of notification should we have? Do we need to have push notifications?
A: If it does not say in the specification, we do not need to, and can have app only notifications. 

We are planning to use Figma, and Github issues. 

# October 17

Here are the october 17th meeting minutes:
Meeting length: 1 hour and 30 minutes 
Location: Cameron Library

CRC Cards:  During the meeting, we decided which classes to model, and made on an outline for each class, which has been completed by Ronan.

Figma: Figma has been started, and  the last remaining items related to user browsing, and notifications need to be completed. 

UserStories: Everyone has been assigned 7-8 Userstories to put in Github. Everyone must assign priorities, sizes, and a completion point (Halfway, or final release).

# October 21

- TA advised starting the project early.
- Follow‑up meeting set for Friday, after which we will begin to code.

# October 25

- Talked about modern java practices, coding standards, and coding conventions to establish
- Coding conventions document to be established with summary of lessons
- Everyone to build the current repo locally to ensure everything works
- Everyone to take a look at git conventions in GIT.md
- Tasks to be assigned to everyone by later today

# November 1

* Alex’s progress:  
  * Worked on fixing authentication setup on his firebase project  
  * Worked on integrating DB accounts with authentication  
  * Next task to start soon: NotificationDB  
* Chase’s progress:  
  * Worked on firebase cloud messaging for push notifications  
  * Worked on notifications page \+ accept/decline dialog  
  * Next task: Cloud functions to send notifications  
  * Next task: Organizer activity main screen  
* Regan’s progress:  
  * Worked on categorize events utility  
  * Next task: Organizer screen for entrant lists (?)  
* Ricky’s progress:  
  * Worked on history/joined events fragment  
  * Next task: Create event fragment  
* Ronan’s progress:  
  * Worked on events db integration  
  * Next task: Finalize and test events DB  
* Vinson’s progress:  
  * Worked on event details screen  
  * Next task: Addressing review comments

Action items

- [ ] See if it’s possible to use google sign in for emulator

# November 14

* Biggest problems:  
  * Unfamiliarity with architecture/promises  
  * Blocked on foundational things needed to integrate (DB & architecture)  
  * Schedule conflicts/lack of time  
  * Firebase setup problems  
    * Use GitHub CI built APK if all else fails  
* Advice:  
  * Try not to git add everything. Add only things that are relevant to your PR\!  
  * Make draft PRs early  
  * Do not use activity tests, use fragment tests instead (utilize existing tools)  
  * Use FirebaseEmulatorTest helper method for creating additional mock accounts  
  * Read and understand logs and share them when trying to debug issues  
  * Use material design and components: [https://m3.material.io/components](https://m3.material.io/components)  
* Tasks:  
  * Alexander to finish event poster storage  
  * Ricky to work on event filtering screen  
  * Vinson to work on Admin activity  
  * Regan to finish search fragment  
  * Ronan to finish edit profile fragment and work on organizer event details

Action items

- [ ] Assign github issues as per tasks above  
- [ ] Link how to do filtering (livedata) for Ricky  
- [ ] Assign Alexander a task on Monday  
- [ ] Overview of Architecture and Promises for everyone\!

# November 18

* Asked TA some questions:
  - Does organizer need to do anything other than choose selection limit to “set the system”? - Just number
  - Does the user need to see anything more than a generic lottery selection policy? - Just text about shuffling policy
  - Are we graded on edge case bugs avoidance, load testing etc? - Edge cases regarding UI/UX but not load testing
  - Are we graded on UI design? - Functionally similar to the initial mock ups
  - Are we graded on app functionality? - CI/CD, Push notification, etc features
  - Are we graded on responsiveness? - Reasonably responsive but not necessarily super fast
  - What are the weights for all of these? - N/A


* Discussed an overview of the app architecture
  - Abstract class based design in order to promote reusability
  - Three main activities, all extending from Architecture Activity
  - Navigation component sets up and auto handles navigation between these components within an activity
  - Make reusable fragments and extend from them
* Discussed an tutorial of promises and how concurrent tasks work
  - Small overview of experimental Promise.launch API
* Discussed EditEventActionsFragment in detail and how to understand it
* Discussed next tasks and guidance regarding them
  - Admin activity work assigned to Vinson
  - Filter functionality and brainstorming with Ricky
  - Poster functionality discussion with Alexander
  - Edit Profile finish up by Ronan
  - Search functionality brainstorming with Regan

# Nov 30, 2025 |
## Logout Evently Sync
Attendees: Alexander Bradley, Chase Maity, Ronan St Amand, Regan Ng, Vinson Lou, Ricky Minhas

### Notes
* Use ScrollView for event details and make map into its own dialog fragment
* Fine/Coarse location - don’t prompt both
* Loading inside button for long running stuff (Join waitlist)
* Back towards sign in from register
* Cancel login shows infinitely loading wheel
* QR code bottom sheet could use a full horizontal share button at the bottom.
* Fix locations still showing up even when user has left waiting list
* Pressing the navigation buttons too fast can crash the app.
* As an entrant I want to receive notification of when I am not chosen on the app (when I "lose" the lottery)
* Notifications should show the event name or something! 
* Cascading when user is deleted
* Make sure event deletion deletes images (delete an event and open admin browse images - see if it crashes)
* Default image in a nice imageview for events
* Splash screen
* Names need to be shown not emails


### Action items
* Check time tests failing
* Tests for filter
* Test with inputting and changing phone numbers manually on the UI