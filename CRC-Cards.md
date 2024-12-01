# AdminEventArrayAdapter

| Responsibilities                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | Collaborators                                |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------- |
| \- Displays a list of all events created on the app<br>- Displays event name for each of all events created on the app<br>- Displays event location for each of all events created on the app<br>- Displays event date for each of all events created on the app<br>- Displays event description for each of all events created on the app<br>- Displays event facility for each of all events created on the app<br>- Displays days left to register for each of all events created on the app<br>- Displays total spots for each of all events created on the app<br>- Stores number of available spots left for each of all events created on the app | Event, AdminActivity, Admin, Organizer, User |

# AdminFacilitiesArrayAdapter

| Responsibilities                                                                                                                                                                                                                                                        | Collaborators                                             |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------- |
| \- Displays a list of all facilities created on the app<br>- Display facility name for each of all facilities created on the app<br>- Displays location for each of all facilities created on the app<br>- Displays owner for each of all facilities created on the app | Organizer, Facility, Admin, AdminFacilitiesActivity, User |

# AdminImagesArrayAdapter

| Responsibilities                               | Collaborators                                                    |
| ---------------------------------------------- | ---------------------------------------------------------------- |
| \- Displays all the images uploaded on the app | Organizer, Admin, Entrant, User, Facility, FacilitySetupFragment |

# AdminQRArrayAdapter

| Responsibilities                                                                                                    | Collaborators                            |
| ------------------------------------------------------------------------------------------------------------------- | ---------------------------------------- |
| \- Displays all the QR Code created on the app<br>- Displays event name for each of all QR codes created on the app | Event, Organizer, Admin, AdminQRActivity |

# AdminUsersArrayAdapter

| Responsibilities                                                                                                                                                                                                                                                                                                                | Collaborators                                                        |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| \- Displays all the users registered on the app<br>- Displays first name for each of all users registered on the app<br>- Displays last name for each of all users registered on the app<br>- Displays email for each of all users registered on the app<br>- Displays phone number for each of all users registered on the app | User, Organizer, Admin, Entrant, AdminUsersActivity, ProfileActivity |

# BitmapGenerator

| Responsibilities                                                                                                                                           | Collaborators                              |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------ |
| \- Generates a deterministic color based on user's deviceID<br>- Generates a personalized profile photo of a user<br>- Applies color filters to the bitmap | \- User, Organizer, Admin, ProfileFragment |

# EventArrayAdapter

| Responsibilities                                                                                                                                     | Collaborators                                                                                                                   |
| ---------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| \- Displays event name<br>- Displays Event description<br>- Displays event photo uploaded by Organizer<br>- Displays pending notification to entrant | Event, EventEditFragment, EventDetailsFragment, PhotoPicker, Organizer, User, Entrant, Notification, NotificationSenderFragment |

# PhotoPicker

| Responsibilities                                                                                                                                                       | Collaborators                                                                                                   |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| \- Open User's photo library on their device<br>- Enables users to select a photo from their photo library in their device<br>- Enables users to upload selected photo | User, Entrant, Organizer, Admin, ProfileActivity, EventEditFragment, CreateEventFragment, FacilitySetupFragment |

# SlidePagerAdapter

| Responsibilities                          | Collaborators            |
| ----------------------------------------- | ------------------------ |
| \- Displays QR Code Scanning instructions | InstructionSlideFragment |

# WaitlistAdapter

| Responsibilities                                                                                                                                                                                                                | Collaborators                                                         |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| \- Displays entrant's first name<br>- Displays entrant's last name<br>- Displays entrant's Device ID<br>- Displays entrant's profile photo<br>- Displays event name<br>- Enables organizer to cancel an entrant from their event | User, Entrant, Event, EventDetailsFragment, ProfileActivity, Database |

# EntrantEventOptionsDialogFragment

| Responsibilities                                                                                               | Collaborators                                                                   |
| -------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| \- Enables entrants to manage event options<br>- Retrieves event details<br>- Displays entrant's event options | Entrant, Event, EventDetailsAdapter, EventsFragment, EventDetailsDialogFragment |

# EventDetailsDialogFragment

| Responsibilities                                                                                                                                                                                                                                                                                                                                                | Collaborators                                                                           |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| \- Enables entrant to join an event's waitlist<br>- Stores entrant details in event's waitlist<br>- Adds event entrant registered in to entrant's waitlisted events<br>- Validates event correctly saved to database<br>- Validates entrant correctly saved to database<br>- Populates event details<br>- Missing event details are displayed in default values | User, Entrant, WaitlistFragment, EventArrayAdapter, EventsFragment, CreateEventFragment |

# FacilitySetupFragment

| Responsibilities                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | Collaborators                                                                                               |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| \- Creates a new facility<br>- Allows organizer to input facility name<br>- Allows organizer to input facility address<br>- Allows organizer to upload an image for the facility<br>- Allows organizer to edit facility name<br>- Allows organizer to edit facility address<br>- Allows organizer to change the uploaded image for the facility<br>- Sets up UI interface for organizer to manage facility details<br>- Queries entrant to become an organizer<br>- Stores facility data into the database<br>- Stores facility details to organizer | Event, EventEditFragment, EventDetailsFragment, Organizer, Facility, PhotoPicker, ProfileActivity, Database |

# CreateEventFragment

| Responsibilities                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | Collaborators                                                                                                                              |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| \- Creates a new event<br>- displays UI for the organizer to input event data<br>- Allows entrant to become an organizer<br>- Allows organizer input of an event name<br>- Allows organizer to input event date<br>- Allows organizer to input event description<br>- Allows organizer to input spots available<br>- Allows organizer to input waitlist capacity<br>- Allows organizer to input when registration opens<br>- Allows organizer to input when registration closes<br>- Allows organizer to input event price<br>- Allows organizer to input event start date<br>- Allows organizer to input event end date<br>- Allows organizer to upload event image from their camera roll | Entrant, Organizer, PhotoPicker, Database, Event, EventEditFragment, EventDetailsFragment, EventOptionsDialogFragment, EmptyEventsFragment |

# EventOptionsDialogFragment

| Responsibilities                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | Collaborators                                                                                                                                                                                                                                                         |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| \- Provides options for an event<br>- Sends an announcement to entrants<br>- Sends an announcement to entrants selected to participate in event<br>- Stores attendees<br>- Stores event's map<br>- Stores check-in code<br>- Stores pending list<br>- Stores waitlist<br>- Stores enrolled entrants<br>- Stores cancelled users<br>- initiates lottery<br>- Stores selected entrants after lottery<br>- Updates pending list with selected entrants<br>- Displays selected entrants/winners<br>- Updates events page UI for selected entrants<br>- Generates QR Code for the event<br>- Hashes event ID<br>- uploads QR Hash to database<br>- uploads hashed event ID to database<br>- Creates an image view of QR Code<br>- Stores event's current QR Code<br>- Generates event code<br>- Generates QR Code bitmap<br>- deletes an event<br>- Displays event location on a map | Event, EventDetailsFragment, EventEditFragment, Organizer, Entrant, User, EventsFragment, Notification, MyFirebaseMessagingService, ProfileFragment, QRCodeUtil, QRHelpFragment, WaitlistFragment, MarkedMapFragment, NotificationSenderFragment, CreateEventFragment |

# EmptyEventsFragment

| Responsibilities                                                                                                                                                                                                                                         | Collaborators                                                                                                    |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| \- Displays a message to users indicating there are no events<br>- Provides option for user to become an organizer<br>- Provides options for user to create a facility<br>- Provides an option for the user to create an event after creating a facility | CreateEventFragment, User, Entrant, Organizer, EventArrayAdapter, AdminEventArrayAdapter, AdminFacilitiesAdapter |

# EventDetailsFragment

| Responsibilities                                                                                                                                                                                                                                                                                                                                                                                                                     | Collaborators                                                                        |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| \- Displays event details to an entrant according to their status (Chosen or not).<br>- Allows entrant to join event's waitlist<br>- Allows entrant to leave event's waitlist<br>- Validate event in database<br>- Validate entrant in database<br>- Displays dialogue box that the entrant successfully left an event's waitlist<br>- Displays dialogue box confirming that entrant has successfully joined an event's waiting list | User, Entrant, WaitlistAdapter, WaitlistFragment, Event, Database, EventEditFragment |

# EventEditFragment

| Responsibilities                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | Collaborators                                                                                                                                                                     |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| \- Displays UI components to edit event details<br>- Allows organizer to edit event name<br>- Allows organizer to edit event date<br>- Allows organizer to edit event description<br>- Allows organizer to edit spots available<br>- Allows organizer to edit waitlist capacity<br>- Allows organizer to edit when registration opens<br>- Allows organizer to edit when registration closes<br>- Allows organizer to edit event price<br>- Allows organizer to edit event start date<br>- Allows organizer to edit event end date<br>- Allows organizer to edit uploaded image<br>- Upload event details to the database<br>- Ensures all details are correctly input by the organizer<br>- Sends announcement to users regarding updated event details | Entrant, Organizer, PhotoPicker, Database, Event, EventDetailsFragment, EventOptionsDialogFragment, Database, Notifcation, NotificationSenderFragment, MyFirebaseMessagingService |

# EventsFragment

| Responsibilities                                                                                                                                | Collaborators                                                                                     |
| ----------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| \- Displays a list of events<br>- Loads events from Database<br>- Navigates user to an editing screen of an event<br>- acquires User's deviceID | Event, EventEditFragment, EventDetailsFragment, Organizer, EventArrayAdapter, Database, App, User |

# InstuctionSlideFragment

| Responsibilities                          | Collaborators     |
| ----------------------------------------- | ----------------- |
| \- Displays QR Code Scanning Instructions | SlidePagerAdapter |

# MarkedMapFragment

| Responsibilities                                                                             | Collaborators                                                                            |
| -------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| \- Displays markers of all users in an event's waiting list on a map<br>- Gets user location | User, Entrant, Event, EventDetailsFragment, EventOptionsDialogFragment, WaitlistFragment |

# NotificationSenderFragment

| Responsibilities                                                                                                                                                                                                                                                                   | Collaborators                                                                  |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| \- Sends notification to users in current waitlist of an event<br>- Sends notification to entrants that are invited to participate to the event<br>- Sends notification to entrants enrolled to an event<br>- Sends notification to entrants who have been cancelled from an event | User, Entrant, Organizer, EventEditFragment, EventOptionsDialogFragment, Event |


# User

| Responsibilities                                                                     | Collaborators       |
| ------------------------------------------------------------------------------------ | ------------------- |
| Joins the waiting list for a specific event                                          | Event               |
| Unjoins a waiting list for a specific event                                          | Event               |
| Provides personal information such as name, email, optional mobile number            | Admin               |
| View event details                                                                   | Event               |
| Joins a waiting list for a specific event                                            | Event               |
| Unjoins a waiting list for a specific event                                          | Event               |
| Register for an event                                                                | Event               |
| Receives notification if chosen                                                      | Event, Notification |
| Receives notification if not chosen                                                  | Event, Notification |
| Opts in in receiving notifications                                                   | Notification        |
| Opts out in receiving notifications                                                  | Notification        |
| Accepts invitation                                                                   | Event               |
| Declines invitation                                                                  | Event               |
| Get a chance to be chosen from the waiting list if another user declines to register | Event               |

# UserEditProfileActivity

| Responsibilities                                                                                                             | Collaborators |
| ---------------------------------------------------------------------------------------------------------------------------- | ------------- |
| extends user class                                                                                                           | User          |
| Updates user profile information for e.g. name, email and optional phone number                                              | User          |
| Uploads a profile picture for personalization purposes                                                                       | User          |
| Removes profile picture if desired                                                                                           | User          |
| Default profile photo before user uploads an image is the first letter of their first name and first letter of their surname | User          |

# Organizer

| Responsibilities                                                                                               | Collaborators      |
| -------------------------------------------------------------------------------------------------------------- | ------------------ |
| extends user class                                                                                             | User               |
| Create a new event                                                                                             | Event              |
| Store hash data of QR Code in database                                                                         | Event              |
| Generate a unique QR Code for the event they create                                                            | Event              |
| View list of entrants joined in their event created                                                            | Event              |
| View list of all chosen entrants invited to apply                                                              | Event              |
| View a list of all cancelled entrants                                                                          | Event              |
| View list of entrants who registered                                                                           | Event              |
| View a list of entrants who declined to register                                                               | Event              |
| Sends notifications to all entrants in waiting list                                                            | User               |
| Sends a notification to all selected entrants                                                                  | User, Notification |
| Sends a notification to all cancelled entrants                                                                 | User, Notification |
| Views a map to see where entrants joined the event waiting list from                                           | Event              |
| Option to limit the number of entrants to an event they created                                                | Event              |
| Upload a poster for their created event                                                                        | Event              |
| Update poster                                                                                                  | Event              |
| Sends notifications to chosen entrants who registered for their events                                         | User               |
| Set the system to sample a specified number of atendees to regsiter for the event                              | User               |
| Draw replacement applicant from pooling system when the previous applicant who was chosen declines to register | User               |
| Create facility profile                                                                                        | Facility           |
| Manage facility profile                                                                                        | Facility           |

# Admin

| Responsibilities                                        | Collaborators                    |
| ------------------------------------------------------- | -------------------------------- |
| extends user class                                      | User                             |
| Create a terms and conditions agreement to users        | User                             |
| Remove events                                           | Event, Organizer                 |
| Remove profiles                                         | User                             |
| Remove images                                           | User                             |
| Remove hashed QR Code data                              | Event, Organizer, User           |
| Browse events                                           | Event                            |
| Browse user profiles                                    | User                             |
| Browse images                                           | User, Event                      |
| Browse Facilities                                       | Facility                         |
| Remove facilities that violate app terms and conditions | User, Event, Organizer, Facility |

# Event

| Responsibilities                                   | Collaborators       |
| -------------------------------------------------- | ------------------- |
| Store event name                                   | Organizer, Facility |
| Store event location                               | Organizer, Facility |
| Store event date                                   | Organizer, Facility |
| Store event description                            | Organizer           |
| Store days left to register                        | Organizer           |
| Store unique QR code for the event                 | Organizer           |
| Manages random raffle to pick users who registered | User                |
|                                                    |                     |

# EventEditActivity

| Responsibilities                        | Collaborators   |
| --------------------------------------- | --------------- |
| extends event class                     | Event           |
| Edit event name                         | Event           |
| Edit event location                     | Event, Facility |
| Edit event date                         | Event           |
| Edit event description                  | Event           |
| Edit duration for days left to register | Event           |

# DatabaseFirestore

| Responsibilities              | Collaborators |
| ----------------------------- | ------------- |
| Add admin to database         | Admin         |
| Add users to database         | User          |
| Add events to database        | Event         |
| Add organizers to database    | Organizer     |
| Remove admin permissions      | Admin         |
| Remove users                  | User          |
| Remove Organizers             | Organizer     |
| Remove Events                 | Event         |
| Add QR Code                   | Event         |
| Remove QR Code                | Event         |
| Query Users                   | User          |
| Query Admins                  | Admins        |
| Query Organizers              | Organizer     |
| Query Events                  | Events        |
| Add Facilities to database    | Facility      |
| Remove facilities to database | Facility      |
| Query Facilities              | Facility      |

# Notification

| Responsibilities                                            | Collaborators                 |
| ----------------------------------------------------------- | ----------------------------- |
| Notify entrants about the event they registered             | User, Event, Admin            |
| Send notification to Organizers when event capacity is full | Event, Organizer              |
| Notify users new events                                     | User, Event                   |
| Notify users for modified event information                 | User, Event, Organizer, Admin |
| Notify users when event is finished                         | User, Event                   |
| Notify users changes in facility information                | Facility, Organizer, Admin   |

# Facility

| Responsibilities                   | Collaborators                       |
| ---------------------------------- | ----------------------------------- |
| Store name of a facility           | Event, Organizer, DatabaseFireStore |
| Store address of a facility        | Event, Organizer, DatabaseFireStore |
| Store capacity of a facility       | Event, Organizer, DatabaseFirestore |
| Validates no duplicated facilities | Organizer, DatabaseFirestore        |

