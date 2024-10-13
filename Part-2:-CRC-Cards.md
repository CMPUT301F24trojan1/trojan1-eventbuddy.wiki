# Part 2: CRC Cards

# User

| Responsibilities                                                                     | Collaborators |
| ------------------------------------------------------------------------------------ | ------------- |
| Joins the waiting list for a specific event                                          |               |
| Unjoins a waiting list for a specific event                                          |               |
| Provides personal information such as name, email, optional mobile number            |               |
| Browse events available to sign up for                                               |               |
| View event details                                                                   | Event         |
| Joins a waiting list for a specific event                                            | Event         |
| Unjoins a waiting list for a specific event                                          | Event         |
| Register for an event                                                                | Event         |
| Receives notification if chosen                                                      |               |
| Receives notification if not chosen                                                  |               |
| Opts in in receiving notifications                                                   |               |
| Opts out in receiving notifications                                                  |               |
| Accepts invitation                                                                   | Event         |
| Declines invitation                                                                  | Event         |
| Get a chance to be chosen from the waiting list if another user declines to regsiter |               |

### UserEditProfileActivity

| Responsibilities                                                                                                             | Collaborators |
| ---------------------------------------------------------------------------------------------------------------------------- | ------------- |
| extends user class                                                                                                           |               |
| Updates user profile information for e.g. name, email and optional phone number                                              |               |
| Uploads a profile picture for personalization purposes                                                                       |               |
| Removes profile picture if desired                                                                                           |               |
| Default profile photo before user uploads an image is the first letter of their first name and first letter of their surname |               |

# Organizer

---

| Responsibilities                                                                                               | Collaborators |
| -------------------------------------------------------------------------------------------------------------- | ------------- |
| extends user class                                                                                             |               |
| Create a new event                                                                                             | Event         |
| Store hash data of QR Code in database                                                                         | Event         |
| Generate a unique QR Code for the event they create                                                            | Event         |
| View list of entrants joined in their event created                                                            |               |
| View list of all chosen entrants invited to apply                                                              |               |
| View a list of all cancelled entrants                                                                          |               |
| View list of entrants who registered                                                                           |               |
| View a list of entrants who declined to register                                                               |               |
| Sends notifications to all entrants in waiting list                                                            | User          |
| Sends a notification to all selected entrants                                                                  | User          |
| Sends a notification to all cancelled entrants                                                                 | User          |
| Views a map to see where entrants joined the event waiting list from                                           |               |
| Option to limit the number of entrants to an event they created                                                |               |
| Upload a poster for their created event                                                                        | Event         |
| Update poster                                                                                                  | Event         |
| Sends notifications to chosen entrants who registered for their events                                         | User          |
| Set the system to sample a specified number of atendees to regsiter for the event                              | User          |
| Draw replacement applicant from pooling system when the previous applicant who was chosen declines to register | User          |

# Admin

| Responsibilities                                        | Collaborators |
| ------------------------------------------------------- | ------------- |
| extends user class                                      |               |
| Create a terms and conditions agreement to users        |               |
| Remove events                                           |               |
| Remove profiles                                         |               |
| Remove images                                           |               |
| Remove hashed QR Code data                              |               |
| Browse events                                           |               |
| Browse user profiles                                    |               |
| Browse images                                           |               |
| Remove facilities that violate app terms and conditions |               |

# Event

| Responsibilities                   | Collaborators |
| ---------------------------------- | ------------- |
| Store event name                   |               |
| Store event location               |               |
| Store event date                   |               |
| Store event description            |               |
| Store days left to register        |               |
| Store unique QR code for the event |               |

# EventEditActivity

| Responsibilities                                   | Collaborators |
| -------------------------------------------------- | ------------- |
| Edit event name                                    | Organizer     |
| Edit event location                                | Organizer     |
| Edit event date                                    | Organizer     |
| Edit event description                             | Organizer     |
| Edit duration for days left to register            | Organizer     |
| Manages random raffle to pick users who registered | User          |