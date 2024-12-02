# CRC Part 4

# AdminEventArrayAdapter

| Responsibilities                                                                  | Collaborators                  |
| --------------------------------------------------------------------------------- | ------------------------------ |
| Displays a list of all events created on the app                                  | Event, AdminActivity           |
| Displays event name for each of all events created on the app                     | Event, AdminActivity           |
| Displays event location for each of all events created on the app                 | Event, AdminActivity, Facility |
| Displays event date for each of all events created on the app                     | Event, AdminActivity           |
| Displays event description for each of all events created on the app              | Event, AdminActivity           |
| Displays event facility for each of all events created on the app                 | Event, AdminActivity, Facility |
| Displays days left to register for each of all events created on the app          | Event, AdminActivity           |
| Displays total spots for each of all events created on the app                    | Event, AdminActivity           |
| Displays number of available spots left for each of all events created on the app | Event, AdminActivity           |
| Displays event image card                                                         | Event, AdminActivity           |
| Allows admin to leave admin view with a button                                    | Admin                          |

# AdminFacilitiesArrayAdapter

| Responsibilities                                                | Collaborators                              |
| --------------------------------------------------------------- | ------------------------------------------ |
| Displays a list of all facilities created on the app            | Facility, AdminFacilityActivity            |
| Display facility name for each of all facilities                | Facility, AdminFacilityActivity            |
| Displays location for each of all facilities created on the app | Facility, AdminFacilityActivity            |
| Displays owner for each of all facilities created on the app    | Facility, AdminFacilityActivity, Organizer |

# AdminImagesArrayAdapter

| Responsibilities                            | Collaborators                                                              |
| ------------------------------------------- | -------------------------------------------------------------------------- |
| Displays all the images uploaded on the app | Organizer<br>Admin<br>Entrant<br>User<br>Facility<br>FacilitySetupFragment |

# AdminQRArrayAdapter

| Responsibilities                                                | Collaborators |
| --------------------------------------------------------------- | ------------- |
| Displays all the QR Code created on the app                     | Event         |
| Displays event name for each of all QR codes created on the app | Event         |

# AdminUsersArrayAdapter

| Responsibilities                                                  | Collaborators            |
| ----------------------------------------------------------------- | ------------------------ |
| Displays all the users registered on the app                      | User, AdminUsersActivity |
| Displays first name for each of all users registered on the app   | User, AdminUsersActivity |
| Displays last name for each of all users registered on the app    | User, AdminUsersActivity |
| Displays email for each of all users registered on the app        | User, AdminUsersActivity |
| Displays phone number for each of all users registered on the app | User, AdminUsersActivity |

# BitmapGenerator

| Responsibilities                                                                        | Collaborators         |
| --------------------------------------------------------------------------------------- | --------------------- |
| Generates a deterministic color based on user's deviceID                                | User, ProfileFragment |
| Generates a personalized profile photo of a user<br>Applies color filters to the bitmap | User, ProfileFragment |

# EventArrayAdapter

| Responsibilities                           | Collaborators              |
| ------------------------------------------ | -------------------------- |
| Displays event name                        | Event, Organizer           |
| Displays Event description                 | Event, Organizer           |
| Displays event photo uploaded by Organizer | Event, Organizer           |
| Displays pending notification to entrant   | Event, Organizer           |
| Displays facility of event                 | Event, Organizer, Facility |

# PhotoPicker

| Responsibilities                                                         | Collaborators                                                                  |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| Open User's photo library on their device                                | User, Entrant, Organizer                                                       |
| Enables users to select a photo from their photo library in their device | ProfileActivity, EventEditFragment, CreateEventFragment, FacilitySetupFragment |
| Enables users to upload selected photo                                   | PhotoPicker, User                                                              |

# SlidePagerAdapter

| Responsibilities                       | Collaborators            |
| -------------------------------------- | ------------------------ |
| Displays QR Code Scanning instructions | InstructionSlideFragment |

# WaitlistAdapter

| Responsibilities                                        | Collaborators                                                         |
| ------------------------------------------------------- | --------------------------------------------------------------------- |
| Displays entrant's first name                           | User, Entrant, Event, EventDetailsFragment, ProfileActivity, Database |
| Displaysentrant's last name                             | User, Entrant, Event, EventDetailsFragment, ProfileActivity, Database |
| Displays entrant's Device ID                            | User, Entrant, Event, EventDetailsFragment, ProfileActivity, Database |
| Displays entrant's profile photo                        | User, Entrant, Event, EventDetailsFragment, ProfileActivity, Database |
| Displays event name                                     | Event                                                                 |
| Enables organizer to cancel an entrant from their event | User, Entrant, Event, EventDetailsFragment, Database                  |

# EntrantEventOptionsDialogFragment

| Responsibilities                         | Collaborators                                                                   |
| ---------------------------------------- | ------------------------------------------------------------------------------- |
| Enables entrants to manage event options | Entrant, Event, EventDetailsAdapter, EventsFragment, EventDetailsDialogFragment |
| Retrieves event details                  | Entrant, Event, EventDetailsAdapter, EventsFragment, EventDetailsDialogFragment |
| Displays entrant's event options         | Entrant, Event, EventDetailsAdapter, EventsFragment, EventDetailsDialogFragment |

---

everything above as of dec 1 22:26

# EventDetailsDialogFragment

| Responsibilities                                                | Collaborators                                                                           |
| --------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| Enables entrant to join an event's waitlist                     | User, Entrant, WaitlistFragment, EventArrayAdapter, EventsFragment, CreateEventFragment |
| Stores entrant details in event's waitlist                      | User, Entrant, WaitlistFragment, EventArrayAdapter, EventsFragment, CreateEventFragment |
| Adds event entrant registered in to entrant's waitlisted events | User, Entrant, WaitlistFragment                                                         |
| Validates event correctly saved to database                     | Event, Database                                                                         |
| Validates entrant correctly saved to database                   | User, Entrant, Database                                                                 |
| Populates event details                                         | EventDetailsFragment, EventsFragment                                                    |
| Missing event details are displayed in default values           | EventDetailsFragment, EventsFragment                                                    |

# FacilitySetupFragment

| Responsibilities                                               | Collaborators                                                                            |
| -------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| Creates a new facility                                         | Event, EventDetailsFragment, Organizer, Facility, PhotoPicker, ProfileActivity, Database |
| Allows organizer to input facility name                        | Organizer, Facility                                                                      |
| Allows organizer to input facility address                     | Organizer, Facility                                                                      |
| Allows organizer to upload an image for the facility           | Organizer, Facility, PhotoPicker                                                         |
| Allows organizer to edit facility name                         | Organizer, Facility                                                                      |
| Allows organizer to edit facility address                      | Organizer, Facility                                                                      |
| Allows organizer to change the uploaded image for the facility | Organizer, Facility, PhotoPicker                                                         |
| Sets up UI interface for organizer to manage facility details  | Event, Facility                                                                          |
| Queries entrant to become an organizer                         | Entrant, Organizer, Database                                                             |
| Stores facility data into the database                         | Facility, Database                                                                       |
| Stores facility details to organizer                           | Facility, Organizer                                                                      |

# CreateEventFragment

| Responsibilities                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | Collaborators                                                                                                                                           |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| \- Creates a new event<br>- displays UI for the organizer to input event data<br>- Allows entrant to become an organizer<br>- Allows organizer input of an event name<br>- Allows organizer to input event date<br>- Allows organizer to input event description<br>- Allows organizer to input spots available<br>- Allows organizer to input waitlist capacity<br>- Allows organizer to input when registration opens<br>- Allows organizer to input when registration closes<br>- Allows organizer to input event price<br>- Allows organizer to input event start date<br>- Allows organizer to input event end date<br>- Allows organizer to upload event image from their camera roll | Entrant<br>Organizer<br>PhotoPicker<br>Database<br>Event<br>EventEditFragment<br>EventDetailsFragment<br>EventOptionsDialogFragment EmptyEventsFragment |

# EventOptionsDialogFragment

| Responsibilities                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               | Collaborators                                                                                                                                                                                                                                                                             |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| \-Provides options for an event<br>- Sends an announcement to entrants<br>- Sends an announcement to entrants selected to participate in event<br>- Displays attendees<br>- Displays event's map<br>- Displays check-in code<br>- Displays pending list<br>- Displays waitlist<br>- Displays enrolled entrants<br>- Displays cancelled users<br>- initiates lottery<br>- Displays selected entrants after lottery<br>- Updates pending list with selected entrants<br>- Displays selected entrants/winners<br>- Updates events page UI for selected entrants<br>- Generates QR Code for the event<br>- Hashes event ID<br>- uploads QR Hash to database<br>- uploads hashed event ID to database<br>- Creates an image view of QR Code<br>- Stores event's current QR Code<br>- Generates event code<br>- Generates QR Code bitmap<br>- deletes an event<br>- Displays event location on a map | Event<br>EventDetailsFragment<br>EventEditFragment<br>Organizer, Entrant<br>User, EventsFragment<br>Notification<br>MyFirebaseMessagingService<br>ProfileFragment<br>QRCodeUtil<br>QRHelpFragment<br>WaitlistFragment<br>MarkedMapFragment NotificationSenderFragment CreateEventFragment |

# EmptyEventsFragment

| Responsibilities                                                                                                                                                                                                                                         | Collaborators                                                                                                                |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| \- Displays a message to users indicating there are no events<br>- Provides option for user to become an organizer<br>- Provides options for user to create a facility<br>- Provides an option for the user to create an event after creating a facility | CreateEventFragment<br>User<br>Entrant<br>Organizer<br>EventArrayAdapter<br>AdminEventArrayAdapter<br>AdminFacilitiesAdapter |

# EventDetailsFragment

| Responsibilities                                                                                                                                                                                                                                                                                                                                                                                                                     | Collaborators                                                                                  |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------- |
| \- Displays event details to an entrant according to their status (Chosen or not).<br>- Allows entrant to join event's waitlist<br>- Allows entrant to leave event's waitlist<br>- Validate event in database<br>- Validate entrant in database<br>- Displays dialogue box that the entrant successfully left an event's waitlist<br>- Displays dialogue box confirming that entrant has successfully joined an event's waiting list | User<br>Entrant<br>WaitlistAdapter<br>WaitlistFragment<br>Event, Database<br>EventEditFragment |

# EventsFragment

| Responsibilities                                                                                                                                | Collaborators                                                                                                   |
| ----------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| \- Displays a list of events<br>- Loads events from Database<br>- Navigates user to an editing screen of an event<br>- acquires User's deviceID | Event<br>EventEditFragment<br>EventDetailsFragment<br>Organizer<br>EventArrayAdapter<br>Database<br>App<br>User |

# InstuctionSlideFragment

| Responsibilities                          | Collaborators     |
| ----------------------------------------- | ----------------- |
| \- Displays QR Code Scanning Instructions | SlidePagerAdapter |

# MarkedMapFragment

| Responsibilities                                                                             | Collaborators                                                                                      |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| \- Displays markers of all users in an event's waiting list on a map<br>- Gets user location | User<br>Entrant<br>Event<br>EventDetailsFragment<br>EventOptionsDialogFragment<br>WaitlistFragment |

# NotificationSenderFragment

| Responsibilities                                                                                                                                                                                                                                                                   | Collaborators                                                                            |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| \- Sends notification to users in current waitlist of an event<br>- Sends notification to entrants that are invited to participate to the event<br>- Sends notification to entrants enrolled to an event<br>- Sends notification to entrants who have been cancelled from an event | User<br>Entrant<br>Organizer<br>EventEditFragment<br>EventOptionsDialogFragment<br>Event |

# WaitlistFragment

| Responsibilities                                                                                                                          | Collaborators                                                                                      |
| ----------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| \- Displays a list of entrants registered in an event<br>- Fetches event details from database<br>- Allows organizer to finalize an event | WaitlistAdapter<br>Database<br>User<br>Entrant<br>Event<br>Organizer<br>EventOptionsDialogFragment |

# Admin

| Responsibilities                                          | Collaborators                                                        |
| --------------------------------------------------------- | -------------------------------------------------------------------- |
| Extends User class                                        | User                                                                 |
| Uses device ID to allow admin privileges through database | Database                                                             |
| Browse QR codes for every event created in the app        | AdminQRActivity                                                      |
| Browse all facilities created by organizers               | Event, Organizer, Facility, AdminFacilityActivity                    |
| Browse all events created in the app                      | Event, Organizer, AdminActivity                                      |
| Browse all images uploaded in the app                     | Event, Facility, User, ProfileActivity, AdminImagesActivity          |
| Browse all users registered in the app                    | Event, User, Entrant, Organizer, ProfileActivity, AdminUsersActivity |

# Database

| Responsibilities                   | Collaborators                            |
| ---------------------------------- | ---------------------------------------- |
| Add admin to database              | Admin                                    |
| Add users to database              | User                                     |
| Add events to database             | Event                                    |
| Add organizers to database         | Organizer                                |
| Remove admin permissions           | Admin                                    |
| Remove users                       | User, Admin, AdminUsersActivity          |
| Remove Organizers                  | Organizer, Admin, AdminActivity          |
| Remove Events                      | Event, Admin, AdminActivity              |
| Add QR Code                        | Event, Organizer                         |
| Remove QR Code                     | Event, Admin, AdminQRActivity            |
| Query Users                        | User                                     |
| Query Admins                       | Admins                                   |
| Query Organizers                   | Organizer                                |
| Query Events                       | Events                                   |
| Add Facilities to database         | Facility                                 |
| Remove facilities to database      | Facility, Admin, AdminFacilitiesActivity |
| Query Facilities                   | Facility, Organizer                      |
| Add entrant to map                 | User                                     |
| Remove entrant in map              | User                                     |
| Adds entrants to waiting list      | User, WaitlistAdapter                    |
| Removes entrants from waiting list | User, WaitlistAdapter, Organizer, Admin  |

# Entrant

| Responsibilities                                                              | Collaborators                         |
| ----------------------------------------------------------------------------- | ------------------------------------- |
| Scans QR Code of an Event                                                     | User, Event, QRHelpFragment           |
| Receives notification from Organizer regarding events they have registered in | Notification, Event, Organizer        |
| Inputs personal information prior to scanning QR Code of an event             | ProfileActivity, User                 |
| Receives notification when chosen to participate to an event                  | Notification, Event, WaitlistFragment |
| Uploads image as their profile photo from their device's camera roll          | PhotoPicker, ProfileActivity          |
| Saves personal information to their profile                                   | ProfileActivity, Database             |

# Event

| Responsibilities                                   | Collaborators          |
| -------------------------------------------------- | ---------------------- |
| Store event name                                   | Organizer, Facility    |
| Store event location                               | Organizer, Facility    |
| Store event date                                   | Organizer, Facility    |
| Store event description                            | Organizer              |
| Store days left to register                        | Organizer              |
| Store unique QR code for the event                 | Organizer              |
| Manages random raffle to pick users who registered | User                   |
| Sends notification to winners                      | User, Notification     |
| Store event banner                                 | PhotoPicker, Organizer |
| Adds users to waitlist                             | User, Entrant          |
| Removes users from waitlist                        | Organizer, Admin       |

# Facility

| Responsibilities                   | Collaborators              |
| ---------------------------------- | -------------------------- |
| Store name of a facility           | Event, Organizer, Database |
| Store address of a facility        | Event, Organizer, Database |
| Store capacity of a facility       | Event, Organizer, Database |
| Validates no duplicated facilities | Event, Organizer, Database |

# Notification

| Responsibilities                                                     | Collaborators                                                                            |
| -------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| Sends a notification to users regarding events they're registered in | Users, NotificationSenderFragment, MyFirebaseMessagingService                            |
| Sends a notification to organizers regarding admin event management  | NotificationSenderFragment, Admin, Database, MyFirebaseMessagingService, Organizer, User |
| Sends a notification to users regarding admin users management       | NotificationSenderFragment, Admin, Database, MyFirebaseMessagingService, Organizer, User |

# Organizer

| Responsibilities                                                                                               | Collaborators                                                              |
| -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| extends user class                                                                                             | User                                                                       |
| Create a new event                                                                                             | Event                                                                      |
| Store hash data of QR Code in database                                                                         | Event                                                                      |
| Generate a unique QR Code for the event they create                                                            | Event                                                                      |
| View list of entrants joined in their event created                                                            | Event                                                                      |
| View list of all chosen entrants invited to apply                                                              | Event                                                                      |
| View a list of all cancelled entrants                                                                          | Event                                                                      |
| View list of entrants who registered                                                                           | Event                                                                      |
| View a list of entrants who declined to register                                                               | Event                                                                      |
| Sends notifications to all entrants in waiting list                                                            | User                                                                       |
| Sends a notification to all selected entrants                                                                  | User, Notification, MyFirebaseMessagingService                             |
| Sends a notification to all cancelled entrants                                                                 | User, Notification, MyFirebaseMessagingService                             |
| Views a map to see where entrants joined the event waiting list from                                           | Event                                                                      |
| Option to limit the number of entrants to an event they created                                                | Event                                                                      |
| Upload a poster for their created event                                                                        | Event                                                                      |
| Sends notifications to chosen entrants who registered for their events                                         | User, Notification, MyFirebaseMessagingService, EventOptionsDialogFragment |
| Set the system to sample a specified number of atendees to regsiter for the event                              | User, Entrant, EventOptionsDialogFragment                                  |
| Draw replacement applicant from pooling system when the previous applicant who was chosen declines to register | User, Entrant, EventOptionsDialogFragment                                  |
| Create facility profile                                                                                        | Facility                                                                   |
| Manage facility profile                                                                                        | Facility                                                                   |
| Generates QR Code for the event created                                                                        | QRCodeUtil, QRHelpFragment                                                 |
| View Map of Entrants                                                                                           | Event, Entrant, Users, MarkedMapFragment                                   |

# SerialBitmap

| Responsibilities               | Collaborators |
| ------------------------------ | ------------- |
| Modifies Bitmap to be passable | Serializable  |
| Implements Serializable        | Serializable  |

# User

| Responsibilities                                      | Collaborators             |
| ----------------------------------------------------- | ------------------------- |
| Provides a template for Admin, Entrant and Organizer  | Admin, Entrant, Organizer |
| Stores information about admin, entrant and organizer | Admin, Entrant, Organizer |

# MyFirebaseMessagingService

| Responsibilities                        | Collaborators                                                      |
| --------------------------------------- | ------------------------------------------------------------------ |
| Sends notification channels to deviceID | User, Entrant, Organizer, Notification, NotificationSenderFragment |

# PfpClickPopupFragment

| Responsibilities                                                                  | Collaborators  |
| --------------------------------------------------------------------------------- | -------------- |
| Allows to determine which actions do depending on the object that instantiates it | DialogFragment |
| Extends DialogFragment                                                            | DialogFragment |

# ProfileFragment

| Responsibilities                                  | Collaborators                      |
| ------------------------------------------------- | ---------------------------------- |
| Displays user details                             | User, ProfileActivity              |
| Displays user profile photo                       | User, ProfileActivity              |
| Displays button for admin to switch to admin view | User, Admin, ProfileActivity       |
| Allows user to change profile photo               | User, ProfileActivity, PhotoPicker |

# QRCodeUtil

| Responsibilities               | Collaborators |
| ------------------------------ | ------------- |
| Generates QR Code for event    | QRActivity    |
| Hashes text relating to events | QRActivity    |

# QRHelpFragment

| Responsibilities                                           | Collaborators |
| ---------------------------------------------------------- | ------------- |
| Provides instructions to user relating to QR code scanning | QRActivity    |

# AdminActivity

| Responsibilities                | Collaborators                                                  |
| ------------------------------- | -------------------------------------------------------------- |
| Allows admin to remove an event | AdminEventArrayAdapter<br>Event<br>Database<br>WaitlistAdapter |

# AdminFacilitiesActivity

| Responsibilities                  | Collaborators                                                                          |
| --------------------------------- | -------------------------------------------------------------------------------------- |
| Allows admin to remove facilities | AdminEventArrayAdapter<br>Event<br>Database<br>Facility<br>AdminFacilitiesArrayAdapter |

# AdminImagesActivity

| Responsibilities                                      | Collaborators                                                                                                                                |
| ----------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| Allows admin to remove any images uploaded in the app | AdminEventArrayAdapter<br>Event<br>Database<br>Facility<br>AdminFacilitiesArrayAdapter<br>AdminImagesAdapter<br>User<br>Entrant<br>Organizer |

# AdminQRActivity

| Responsibilities                                       | Collaborators                                                               |
| ------------------------------------------------------ | --------------------------------------------------------------------------- |
| Allows admin to remove any QR Code uploaded in the app | AdminEventArrayAdapter<br>Event<br>Database<br>User<br>Entrant<br>Organizer |

# AdminUsersActivity

| Responsibilities                        | Collaborators                                                                                                                                |
| --------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| Allows admin to remove users in the app | AdminEventArrayAdapter<br>Event<br>Database<br>Facility<br>AdminFacilitiesArrayAdapter<br>AdminImagesAdapter<br>User<br>Entrant<br>Organizer |

# FocusOverlayView

| Responsibilities                      | Collaborators          |
| ------------------------------------- | ---------------------- |
| Helps device camera to detect QR Code | QRActivity, QRCodeUtil |
| Helps with debugging purposes.        | QRActivity, QRCodeUtil |
# MainActivity

| Responsibilities                                                                  | Collaborators                                                     |
| --------------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| extends AppCompatActivity                                                         | AppCompatActivity                                                 |
| Sets up navigation bar                                                            | User                                                              |
| Establishes a listener for item selection occurrences within BottomNavigationView | User                                                              |
| Manages UI for user                                                               | User, ProfileActivity, EventArrayAdapter, QRActivity, PhotoPicker |

# ProfileActivity

| Responsibilities                                                               | Collaborators                  |
| ------------------------------------------------------------------------------ | ------------------------------ |
| Takes input of user details                                                    | User                           |
| Allows user to save their contact information                                  | User                           |
| Allows users to enable notifications                                           | Notification, Organizer, Admin |
| Allows users to disable notifications                                          | Notification, Organizer, Admin |
| Enables Admin to switch to admin view with a button                            | Admin                          |
| Displays a profile photo customized to the user                                | User                           |
| Allows user to upload a personal profile photo from their device's camera roll | User, Photopicker              |

# QRActivity

| Responsibilities                                     | Collaborators                               |
| ---------------------------------------------------- | ------------------------------------------- |
| Manages QR Code Scanning Functionality               | FocusOverlayView                            |
| Handles navigation on the app after scanning QR Code | MainActivity, EventArrayAdapter, QRCodeUtil |

# SlideshowActivity

| Responsibilities                                            | Collaborators     |
| ----------------------------------------------------------- | ----------------- |
| Sets up layout for user to view instructions of QR Scanning | SlidePagerAdapter |

# WelcomeActivity

| Responsibilities                             | Collaborators |
| -------------------------------------------- | ------------- |
| Displays a welcome screen when the app opens | User          |
| Displays navigation bar for users            | User          |

# ActivityManager

| Responsibilities                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | Collaborators                                                                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| \- Manages the current activity active on the app<br>- Provides access to currently active activity on the app<br>- Tracks active activity throughout the lifecycle of the app<br>- Allows non-fragment class to get current activity<br>- Allows non-fragment class to get current activity<br>- Allows non-activty class to get current activity<br>- Allows non-fragment class to interact with current activity<br>- Allows non-activity class to interact with current activity | WelcomeActivity<br>AdminActivity<br>AdminFacilitiesActivity<br>AdminImagesActivity<br>AdminQRActivity<br>AdminUsersActivity<br>SlideshowActivity<br>MainActivity<br>ProfileActivity<br>PhotoPicker |

# App

| Responsibilities                                           | Collaborators   |
| ---------------------------------------------------------- | --------------- |
| Stores global variables constant across the whole app      | ActivityManager |
| Maintains up-to-date reference to current running activity | ActivityManager |

# EmptyFragmentActivity

| Responsibilities                                    | Collaborators            |
| --------------------------------------------------- | ------------------------ |
| Displays when it's the user's first time on the app | User                     |
| Allows new users to be organizers                   | User, Entrant, Organizer |

