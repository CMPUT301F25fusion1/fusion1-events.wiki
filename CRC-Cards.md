# App Model CRC

<br>

| **AppUser** |  |
|------------|--|
| **Responsibility** | **Collaborators** |
| To be able to use the app and its features according to their roles | UserRoles |
| To link to a user profile for each user | Device |
| *(same as above)* | UserProfile |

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

# Entrant Specific CRCs
