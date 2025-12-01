# App Model CRC

<br>

| **Profile** |  |
|------------|--|
| **Responsibility** | **Collaborators** |
| To be able to use the app and its features according to their roles | UserRoles |
| To link to a user profile for each user | Device|
| To store information of the AppUser like: name, email, contact, etc |  |
| To present this information in the waiting list | WaitingList |
| To present this information of the organizer in the events | Event |
| To store all the Users and their Profiles |  |

<br>

| **role** |  |
|--------------|--|
| **Responsibility** | **Collaborators** |
| To know what the role of the user is, To differentiate UI/Features according to their role  | Entrant, Organizer,  Admin |

<br>

| **Device_Id** |  |
|------------|--|
| **Responsibility** | **Collaborators** |
| To be recognized and represented as users | UserRoles |
| To represent what the role of the user using that device is |  |
| To provide geolocation of the device if the user has joined the waiting list for verification | GeolocationVerifier |

<br>

| **LoadScreenActivity** |  |
|-----------------------|--|
| **Responsibility** | **Collaborators** |
| To recognize the device, the user using it, and their role to set up the UI accordingly | AppUser, UserRole, Device |

<br>

| **GeolocationVerifier** |  |
|-------------------------|--|
| **Responsibility** | **Collaborators** |
| To verify the location of a user in the waiting list so that the Organizer can confirm it is an actually interested user. | Device, WaitingList, Organizer, EntrantUser |

<br>

| **Events** |  |
|-----------|--|
| **Responsibility** | **Collaborators** |
| Represents the event organizer has posted along with all the required information | Organizer |
| Represents the event to a entrant user and lets them join the waiting list if interested | Entrant,  WaitingList |
| Links to the QR code | QRcode |
| Presents the Poester Image of the event | imageUrl |
| To store all the events posted | |

<br>

| **waitingList** |  |
|------------------|--|
| **Responsibility** | **Collaborators** |
| To store a list of all interested entrant users for an event | Entrant |
| To provide a sample to select entrant users from for the lottery | LotteryConductor |
| To let the organizer view and manage users interested in their event | Organizer, Event |
| To let organizer see the location of the EntrantUser in the lottery | GeolocationVerifier |

<br>

| **Invited** |  |
|--------------------------|--|
| **Responsibility** | **Collaborators** |
| To store all the entrant users who are participating in the event, selected through the lottery | EntrantUser,  LotteryConductor |
| View and manage which of the entrant users selected from the pool are participating | Organizer |
| To let the Organizer manually remove a entrant user from the list | Event |
| To remove entrant users from the list if they cancel participation and activate the lottery again for remaining seats | WaitingList |

<br>
| **Accepted** |  |
|--------------------------|--|
| **Responsibility** | **Collaborators** |
| To store all the entrant users who accepted the invitation | Invited, Entrant |

<br>

| **Canceled** |  |
|--------------------------|--|
| **Responsibility** | **Collaborators** |
| To store all the entrant users whose invitation were canceled | Invited, Organizer, Entrant |

<br>

| **EntrantSampler** |  |
|----------------------|--|
| **Responsibility** | **Collaborators** |
| Conducts a lottery on the waiting list to select the final participant list | WaitingList, FinalParticipantList, Event |

<br>

| **QRcode** |  |
|------------|--|
| **Responsibility** | **Collaborators** |
| To represent and link an event in a QR form that a entrant user can scan to view the event | Entrant, Organizer, Event |

<br>

| **ImageUrl** |  |
|------------------|--|
| **Responsibility** | **Collaborators** |
| To provide visual representation for the event in the form of a poster | Event |

<br>

| **Images** |  |
|---------------------|--|
| **Responsibility** | **Collaborators** |
| To store and manage all poster images associated with events | PosterImage |


<br>

# Entrant User Specific CRCs

<br> 

| **Entrant** |  |
|----------|--|
| **Responsibility** | **Collaborators** |
| To represent an AppUser with a Entrant User Role | role |
| To view events posted in the app | Event,  EntrantHomeActivity  |
| To enter the waiting list for an interested event | waitingList |
| To be pooled in the lottery for the final participant list | LotteryConductor |
| To scan a QR code to view the event | QRcodeScanner |
| To receive notifications as per their preference | Notification |
| To cancel a registration to be removed from the final list | FinalParticipantList |
| To view the history of all registered events (participated or not) | YourEventsActivity, YourPastEventsActivity |


<br>

| **EntrantHomeActivity** |  |
|---------------------|--|
| **Responsibility** | **Collaborators** |
| To represent an event to an entrant user with required information | Entrant |
| To let the entrant user register to a waiting list of the event | waitingList |
| To let the entrant accept or decline an invitation to an event | invitedList |
| To let the entrant user cancel their registration from the waiting list or final participant list | FinalParticipantList |
| To add the event to the entrant user history if registered for the waiting list | YourEventsActivity, YourPastEventsActivity |

<br>

| **EventDetailActivity** | |
|---------------------|--|
| **Responsibility** | **Collaborators** |
| To display event details: title, description, date, signups | Event |
| To handle joining the waiting list for an event | Event, Entrant, Firebase Firestore |
| To handle leaving the waiting list for an event | Event, Entrant, Firebase Firestore |
| To navigate back to home or your events | EntrantHomeActivity, YourEventsActivity, YourPastEventsActivity |
| To display current user info in the context of the event | Entrant |

<br>

| **YourEventsActivity** | |
|---------------------|--|
| **Responsibility** | **Collaborators** |
| To retrieve the entrant user’s events from Firestore | Entrant, Event |
| To display entrant’s joined or waiting list events in RecyclerView | EventAdapter |
| To allow navigation to past events and back to home screen | EntrantHomeActivity |
| To update the UI when event list changes | EventAdapter |

<br>

| **YourPastEventsActivity** | |
|---------------------|--|
| **Responsibility** | **Collaborators** |
| To retrieve the entrant user’s events from Firestore | Entrant, Event |
| To display entrant’s events after the event date in RecyclerView | EventAdapter |
| To allow navigation to current events and back to home screen | EntrantHomeActivity |
| To update the UI when event list changes | EventAdapter |

<br>

| **EventAdapter** | |
|---------------------|--|
| **Responsibility** | **Collaborators** |
| Bind event data to card views for entrant | Event, Entrant |
| To handle click events on event cards to open details | EventDetailActivity, Entrant |
| To provide the number of events to RecyclerView | Event |
| To update events RecyclerView by selected filters | Event |
| Support data updates in the event list | Event, Entrant |

<br>

| **Notification** |  |
|------------------|--|
| **Responsibility** | **Collaborators** |
| To notify the user about their status in draw of a event | Entrant, Organizer, WaitingList, Event, NotificationHelperClass |
| To store all notifications sent by an organizer | Organizer, Notification, EntrantUser |


<br>

| **NotificationHelperClass** |  |
|-------------------------|--|
| **Responsibility** | **Collaborators** |
| To handle the notifications, send them to users | Event, Entrant, Notification, WaitingList, Invited, Canceled |

<br>

| **NotificationsActivity** |  |
|---------------------|--|
| **Responsibility** | **Collaborators** |
| To let an entrant view all notifications received by them |  Notification, Entrant |

<br>
| **AdminBrowseNotificationsActivity** |  |
|---------------------|--|
| **Responsibility** | **Collaborators** |
| To let an admin view all notifications in the system and manage them |  Notification, Admin |

<br>

| **QRcodeScanner** |  |
|-------------------|--|
| **Responsibility** | **Collaborators** |
| To scan a QR code and show the event linked to it to the user | User, QRcode, Event |

<br>

# Organizer Specific CRCs

<br>

| **Organizer** |  |
|---------------|--|
| **Responsibility** | **Collaborators** |
| To represent an AppUser with Organizer Role | UserRole, Profile |
| To post an event with the required details | EventsModel, OrganizerHomeActivity |
| To edit existing events | EventsModel |
| To delete events they own | EventsModel |
| To view full event details including lists | EventCreatedDialogFragment |
| To view all events they have posted | OrganizerHomeActivity |
| To manage invited, waiting, cancelled, confirmed entrant lists | UsersAdapter, EventsModel |
| To create a QR code for their event to post it | QRcodeCreator, EventCreatedDialogFragment |


<br>

| **EventCreatedDialogFragment** |  |
|------------------------------|--|
| **Responsibility** | **Collaborators** |
| Display full event details after creation or when viewed | EventsModel |
| Generate a QR code for the event| |
| Display invited list, waiting list, cancelled list | UsersAdapter |
| Open CancelledEntrantsDialogFragment | CancelledEntrantsDialogFragment |
| Open FinalEntrantsDialogFragment | FinalEntrantsDialogFragment |
| Open WaitingEntrantsDialogFragment | WaitingEntrantsDialogFragment |
| Load and update geolocationRequired flag | FirebaseFirestore |

<br>

| **CancelledEntrantsDialogFragment** |  |
|-----------------------------------------------|--|
| **Responsibility** | **Collaborators** |
| Display list of cancelled entrants | UsersAdapter |
| Fetch entrant names from Firestore (via UsersAdapter)  | FirebaseFirestore |
| Read event ID for context  | EventsModel |

<br>

| **WaitingEntrantsDialogFragment** |  |
|-----------------------------------------------|--|
| **Responsibility** | **Collaborators** |
| Display waiting list for an event | UsersAdapter |
| Allow organizer to view entrants waiting for selection  | EventsModel |

<br>

| **FinalEntrantsDialogFragment** |  |
|-----------------------------------------------|--|
| **Responsibility** | **Collaborators** |
| Display confirmed entrants | UsersAdapter |
| Export final list as CSV  | FirebaseFirestore |
| Query entrant profile for each user | Profile |
| Open system share sheet | Android Intent |

<br>

| **UsersAdapter** |  |
|-----------------------------------------------|--|
| **Responsibility** | **Collaborators** |
| Bind entrant names and data into RecyclerView | FirebaseFirestore |
| Show / hide cancel button  | OrganizerHomeActivity |
| Handle cancellation logic through Firestore transactions | FirebaseFirestore, Events collection |
| Move entrant from invited → cancelled | EventsModel |
| Trigger notifications for cancelled users  | NotificationHelperClass |
| Run draw after cancellation | DrawHelper |
| Manage dynamic removal of users from UI | RecyclerView |

<br>

| **EventsModel** |  |
|-----------------------------------------------|--|
| **Responsibility** | **Collaborators** |
| Store all event metadata | FirebaseFirestore |
| Store and manage lists: waiting, invited, cancelled, confirmed | UsersAdapter |
| Provide helper methods to modify waiting list	| OrganizerHomeActivity |
| Provide geolocationRequired flag | EventCreatedDialogFragment |
| Model object for adapters & fragments | EventsAdapter, EventCreatedDialogFragment |

<br>

# Admin Specific CRCs

<br>

| **Admin** |  |
|-----------|--|
| **Responsibility** | **Collaborators** |
| To represent an AppUser with Admin Role | UserRole |
| To be able to view and remove events | AdminEvent_ViewerManager |
| To be able to view or remove user profiles | AdminUserProfile_ViewerManager |
| To be able to view the notification log | AdminNotificationLog_Viewer |

<br>

| **AdminHomeActivity** |  |
|-----------------------------|--|
| **Responsibility** | **Collaborators** |
| To allow the admin to view and remove any event | EventList |

<br>

| **AdminBrowseProfilesActivity** |  |
|-----------------------------------|--|
| **Responsibility** | **Collaborators** |
| To allow the admin to view and remove users or user profiles | Profile |

<br>


| **AdminBrowseImagesActivity** |  |
|-----------------------------------|--|
| **Responsibility** | **Collaborators** |
| To allow the admin to view and remove images posted in the app. | Images |

<br>

| **AdminBrowseEventsActivity** |  |
|-----------------------------------|--|
| **Responsibility** | **Collaborators** |
| To allow the admin to view and remove events posted in the app. | Images |

<br>

| **AdminNotificationLog_Viewer** |  |
|-------------------------------|--|
| **Responsibility** | **Collaborators** |
| To allow the admin to view any notifications sent by any organizer to any user | NotificationLog |
