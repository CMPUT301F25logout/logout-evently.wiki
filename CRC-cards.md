Author: Ronan St. Amand ([@superaws](https://github.com/Superaws))

### Class: **User**
### Responsibilities:
- Represents app user
- Join events
- Leave events
- View and filter events
- View event details
- View and track event history
- Respond to invitations
- Manage profile (create, update, delete)
- Recieve and manage notifications
- Store location
- Authenticate via device
### Collaborators:
- Organizer
- Admin
- Event
- Notification

---

### Class: **Organizer**
### Responsibilities:
- Create events
- Manage event details (title, description, location, time)
- Manage event posters (upload, update)
- Set event requirements (registration period, geolocation, entrant limit, selection amount)
- Delete owned events
- View and manage entrants (cancel entrants, replace cancelled entrants)
- Export enrolled entrant list in CSV
- Send notifications
### Collaborators:
- User
- Event
- Notification

---

### Class: **Admin**
### Responsibilities:
- Browse events, images, and users
- Remove events, images, and users
- View notification logs
### Collaborators:
- User
- Event
- Notification

---

### Class: **AccountDB**
### Responsibilities:
- Fetches account information from the FirestoreDB, including information about users, organizer, and Admin accounts
- Responsible for deleting accounts
- Responsible for storing accounts
### Collaborators:
- User
- Organizer
- Admin
- Firestore

---

### Class: **Event**
### Responsibilities:
- Store event details (name, description, time, location, poster, organizer, requirements, entrant limit, selection limit)
- Store lists of entrants (all, chosen, cancelled, enrolled)
- Create QR code
### Collaborators:
- User
- Organizer
- Event
- Notification
- Stored in an EventDB

---

### Class: **EventDB**
### Responsibilities:
- Interacts with Firestore for fetching, storing, and destroying events
- Each event stores the enrolled users, and their status, such as "Winner".
- Fetches posters for events.
### Collaborators:
- Event
- Organizer
- Users
- Firestore

---

### Class: **Notification**
### Responsibilites:
- Represents self
- Appears in the notification page
- Manages opt in/out setting behaviour
- Log messages
- Stored in a NotificationDB
- Each notification is linked to an event, and an event user channel (such as Winners, or Losers)
### Collaborators:
- Organizer
- Event
- Admin
- NotificationDB
- User

---

### Class: **NotificationDB**
### Responsibilities:
- Interacts with Firestore for fetching, storing, and destroying notificiations
- Fetches a user's notifcations
- Sends an event's notification to users
### Collaborators:
- Notification
- Event
- Users
- Firestore

---

### Class: **Firestore**
### Responsibilities:
- Contains account information
- Contains event information
- Contains Notifications
### Collaborators:
- Notification
- Event
- Users
- Firestore