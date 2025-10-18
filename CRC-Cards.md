# App Model CRC

<br>

| **AppUser** |  |
|------------|--|
| **Responsibility** | **Collaborators** |
| To be able to use the app and its features according to their roles | UserRoles |
| To link to a user profile for each user | Device |
| | UserProfile |

<br>

| **UserProfile** |  |
|------------------|--|
| **Responsibility** | **Collaborators** |
| To store information of the AppUser like: name, email, contact, etc | AppUser |
| To present this information in the waiting list | WaitingList |
| To present this information of the organizer in the events | Event |

<br>

| **UserProfileList** |  |
|---------------------|--|
| **Responsibility** | **Collaborators** |
| To store all the Users and their Profiles | AppUser |
|  | UserProfile |

<br>

| **UserRole** |  |
|--------------|--|
| **Responsibility** | **Collaborators** |
| To know what the role of the user is amongst: Entrant User, Organizer, Admin | EntrantUser |
| To differentiate UI/Features according to their role | Organizer |
|  | Admin |

<br>

| **Device** |  |
|------------|--|
| **Responsibility** | **Collaborators** |
| To be recognized and represented as users | UserRoles |
| To represent what the role of the user using that device is | DeviceRecognizer |
| To provide geolocation of the device if the user has joined the waiting list for verification | GeolocationVerifier |

<br>

| **DeviceRecognizer** |  |
|-----------------------|--|
| **Responsibility** | **Collaborators** |
| To recognize the device, the user using it, and their role to set up the UI accordingly | AppUser |
|  | UserRole |
|  | Device |

<br>

| **GeolocationVerifier** |  |
|-------------------------|--|
| **Responsibility** | **Collaborators** |
| To verify the location of a user in the waiting list so that the Organizer can confirm it is an actually interested user. | Device |
|  | WaitingList |
|  | Organizer |
|  | EntrantUser |

<br>

| **Event** |  |
|-----------|--|
| **Responsibility** | **Collaborators** |
| Represents the event organizer has posted along with all the required information | Organizer |
| Represents the event to a entrant user and lets them join the waiting list if interested | EntrantUser |
| Links to the QR code | QRcode |
| Presents the Poester Image of the event | PosterImage |
|  | WaitingList |
 
<br>

| **EventList** |  |
|---------------|--|
| **Responsibility** | **Collaborators** |
| To store all the events posted | Event |

<br>

| **WaitingList** |  |
|------------------|--|
| **Responsibility** | **Collaborators** |
| To store a list of all interested entrant users for an event | EntrantUser |
| To provide a sample to select entrant users from for the lottery | LotteryConductor |
| To let the organizer view and manage users interested in their event | Organizer |
|  | Event |
|  | GeolocationVerifier |

<br>

| **FinalParticipantList** |  |
|--------------------------|--|
| **Responsibility** | **Collaborators** |
| To store all the entrant users who are participating in the event | EntrantUser |
| View and manage which of the entrant users selected from the pool are participating | Organizer |
| To let the Organizer manually remove a entrant user from the list | Event |
| To remove entrant users from the list if they cancel participation and activate the lottery again for remaining seats | WaitingList |
|  | LotteryConductor |

<br>

| **LotteryConductor** |  |
|----------------------|--|
| **Responsibility** | **Collaborators** |
| Conducts a lottery on the waiting list to select the final participant list | WaitingList |
|  | FinalParticipantList |
|  | Event |

<br>

| **QRcode** |  |
|------------|--|
| **Responsibility** | **Collaborators** |
| To represent and link an event in a QR form that a entrant user can scan to view the event | EntrantUser |
|  | Organizer |
|  | Event |

<br>

| **QRcodeCreator** |  |
|-------------------|--|
| **Responsibility** | **Collaborators** |
| To create a unique QR code for each event for the organizer to publish | QRcode |
|  | Organizer |
|  | Event |

<br>

| **PosterImage** |  |
|------------------|--|
| **Responsibility** | **Collaborators** |
| To provide visual representation for the event in the form of a poster | Event |

<br>

| **PosterImageList** |  |
|---------------------|--|
| **Responsibility** | **Collaborators** |
| To store and manage all poster images associated with events | PosterImage |
|  |  |

<br>

# Entrant User Specific CRCs

<br> 

| **EntrantUser** |  |
|----------|--|
| **Responsibility** | **Collaborators** |
| To represent an AppUser with a Entrant User Role | UserRole |
| To view events posted in the app | Event |
| To enter the waiting list for an interested event | WaitingList |
| To be pooled in the lottery for the final participant list | LotteryConductor |
| To scan a QR code to view the event | QRcodeScanner |
| To receive notifications as per their preference | Notification |
| To cancel a registration to be removed from the final list | FinalParticipantList |
| To view the history of all registered events (participated or not) | EntrantUser_History |
|  | EntrantUser_EventViewer |

<br>

| **EntrantUser_EventViewer** |  |
|---------------------|--|
| **Responsibility** | **Collaborators** |
| To represent an event to an entrant user with required information | EntrantUser |
| To let the entrant user register to a waiting list of the event | WaitingList |
| To let the entrant user cancel their registration from the waiting list or final participant list | FinalParticipantList |
| To add the event to the entrant user history if registered for the waiting list | UserHistory |

<br>

| **Notification** |  |
|------------------|--|
| **Responsibility** | **Collaborators** |
| To notify the user about their pool result | EntrantUser |
|  | Organizer |
|  | WaitingList |
|  | Event |
|  | NotificationManager |

<br>

| **NotificationManager** |  |
|-------------------------|--|
| **Responsibility** | **Collaborators** |
| To handle the notifications management and send them to users | Event |
|  | EntrantUser |
|  | Notification |
|  | WaitingList |
|  | FinalParticipantList |

<br>

| **NotificationLog** |  |
|---------------------|--|
| **Responsibility** | **Collaborators** |
| To store all notifications sent by an organizer | Organizer |
|  | Notification |
|  | EntrantUser |

<br>

| **QRcodeScanner** |  |
|-------------------|--|
| **Responsibility** | **Collaborators** |
| To scan a QR code and show the event linked to it to the user | User |
|  | QRcode |
|  | Event |

<br>

# Organizer Specific CRCs

<br>

| **Organizer** |  |
|---------------|--|
| **Responsibility** | **Collaborators** |
| To represent an AppUser with Organizer Role | UserRole |
| To post an event with the required details | Event |
| To view and manage the waiting list for an event | WaitingList |
| To view and manage the final participant list for an event | FinalParticipantList |
| To view all the events the organizer has posted | OrganizerHistory |
| To create a QR code for their event to post it | QRcodeCreator |
|  | QRcode |
|  | OrganizerEventViewer |

<br>

| **OrganizerEventManagerView** |  |
|------------------------------|--|
| **Responsibility** | **Collaborators** |
| For the organizer to view, post, and manage the event | Event |

<br>

| **Organizer_FinalParticipantList_ManagerView** |  |
|-----------------------------------------------|--|
| **Responsibility** | **Collaborators** |
| For the organizer to view and manage the final participant list. | Event |
| To cancelling a user who has not confirmed their participation  | WaitingList |
| | FinalParticipantList|

<br>

| **OrganizerHistory** |  |
|----------------------|--|
| **Responsibility** | **Collaborators** |
| For the organizer to view all the events they have posted | Event |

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

| **AdminEvent_ViewerManager** |  |
|-----------------------------|--|
| **Responsibility** | **Collaborators** |
| To allow the admin to view and remove any event | EventList |

<br>

| **AdminUserProfile_ViewerManager** |  |
|-----------------------------------|--|
| **Responsibility** | **Collaborators** |
| To allow the admin to view and remove users or user profiles | UserProfileList |

<br>

| **AdminNotificationLog_Viewer** |  |
|-------------------------------|--|
| **Responsibility** | **Collaborators** |
| To allow the admin to view any notifications sent by any organizer to any user | NotificationLog |
