# Part 2: CRC Cards

# User

| Responsibilities                                                                     | Collaborators |
| ------------------------------------------------------------------------------------ | ------------- |
| Joins the waiting list for a specific event                                          | Event         |
| Unjoins a waiting list for a specific event                                          | Event         |
| Provides personal information such as name, email, optional mobile number            | Admin         |
| Browse events available to sign up for                                               | Event         |
| View event details                                                                   | Event         |
| Joins a waiting list for a specific event                                            | Event         |
| Unjoins a waiting list for a specific event                                          | Event         |
| Register for an event                                                                | Event         |
| Receives notification if chosen                                                      | Event         |
| Receives notification if not chosen                                                  | Event         |
| Opts in in receiving notifications                                                   | Event         |
| Opts out in receiving notifications                                                  | Event         |
| Accepts invitation                                                                   | Event         |
| Declines invitation                                                                  | Event         |
| Get a chance to be chosen from the waiting list if another user declines to regsiter | Event         |

# UserEditProfileActivity

| Responsibilities                                                                                                             | Collaborators |
| ---------------------------------------------------------------------------------------------------------------------------- | ------------- |
| extends user class                                                                                                           | User          |
| Updates user profile information for e.g. name, email and optional phone number                                              | User          |
| Uploads a profile picture for personalization purposes                                                                       | User          |
| Removes profile picture if desired                                                                                           | User          |
| Default profile photo before user uploads an image is the first letter of their first name and first letter of their surname | User          |

# Organizer

| Responsibilities                                                                                               | Collaborators |
| -------------------------------------------------------------------------------------------------------------- | ------------- |
| extends user class                                                                                             | User          |
| Create a new event                                                                                             | Event         |
| Store hash data of QR Code in database                                                                         | Event         |
| Generate a unique QR Code for the event they create                                                            | Event         |
| View list of entrants joined in their event created                                                            | Event         |
| View list of all chosen entrants invited to apply                                                              | Event         |
| View a list of all cancelled entrants                                                                          | Event         |
| View list of entrants who registered                                                                           | Event         |
| View a list of entrants who declined to register                                                               | Event         |
| Sends notifications to all entrants in waiting list                                                            | User          |
| Sends a notification to all selected entrants                                                                  | User          |
| Sends a notification to all cancelled entrants                                                                 | User          |
| Views a map to see where entrants joined the event waiting list from                                           | Event         |
| Option to limit the number of entrants to an event they created                                                | Event         |
| Upload a poster for their created event                                                                        | Event         |
| Update poster                                                                                                  | Event         |
| Sends notifications to chosen entrants who registered for their events                                         | User          |
| Set the system to sample a specified number of atendees to regsiter for the event                              | User          |
| Draw replacement applicant from pooling system when the previous applicant who was chosen declines to register | User          |

# Admin

| Responsibilities                                        | Collaborators          |
| ------------------------------------------------------- | ---------------------- |
| extends user class                                      | User                   |
| Create a terms and conditions agreement to users        | User                   |
| Remove events                                           | Event, Organizer       |
| Remove profiles                                         | User                   |
| Remove images                                           | User                   |
| Remove hashed QR Code data                              | Event, Organizer, User |
| Browse events                                           | Event                  |
| Browse user profiles                                    | User                   |
| Browse images                                           | User, Event            |
| Remove facilities that violate app terms and conditions | User, Event, Organizer |

# Event

| Responsibilities                                   | Collaborators |
| -------------------------------------------------- | ------------- |
| Store event name                                   | Organizer     |
| Store event location                               | Organizer     |
| Store event date                                   | Organizer     |
| Store event description                            | Organizer     |
| Store days left to register                        | Organizer     |
| Store unique QR code for the event                 | Organizer     |
| Manages random raffle to pick users who registered | User          |

# EventEditActivity

| Responsibilities                        | Collaborators |
| --------------------------------------- | ------------- |
| extends event class                     | Event         |
| Edit event name                         | Event         |
| Edit event location                     | Event         |
| Edit event date                         | Event         |
| Edit event description                  | Event         |
| Edit duration for days left to register | Event         |

# DatabaseFirestore

| Responsibilities           | Collaborators |
| -------------------------- | ------------- |
| Add admin to database      | Admin         |
| Add users to database      | User          |
| Add events to database     | Event         |
| Add organizers to database | Organizer     |
| Remove admin permissions   | Admin         |
| Remove users               | User          |
| Remove Organizers          | Organizer     |
| Remove Events              | Events        |
| Add QR Code                | Event         |
| Remove QR Code             | Event         |
| Query Users                | User          |
| Query Admins               | Admin         |
| Query Organizers           | Organizer     |
| Query Events               | Events        |

# Notification

| Responsibilities                                            | Collaborators                 |
| ----------------------------------------------------------- | ----------------------------- |
| Notify entrants about the event they registered             | User, Event, Admin            |
| Send notification to Organizers when event capacity is full | Event, Organizer              |
| Notify users new events                                     | User, Event                   |
| Notify users for modified event information                 | User, Event, Organizer, Admin |
| Notify users when event is finished                         | User, Event                   |

