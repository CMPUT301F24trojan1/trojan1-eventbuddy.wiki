# Meeting Notes

Location: CSC 2-62 & Discord
Date: Friday, October 18th
Time: 15:04

Attendees:

- [x] Arib
- [x] Dric
- [ ] Fairuz (personal: schedule conflict)
- [x] Jared
- [x] Jen
- [x] Madelaine

# Agenda

1. Delegate User Stories work for part 3
2. Plan or organize which tasks to prioritize before being able to move forward to the other tasks.

# HalfWay Point Checklist:

- [ ] QR code scanner
- [ ] Organizer for event
- [ ] 1 event, 1 user, 1 organizer
- [ ] class for user, organizer, admin, event, facilities with all the attributes
- [ ] integrate some frontend
- [ ] frontend: make layout and xml
- [ ] backend: start implementing frontend

# Takeaways

For fragments, it's kinda like a portion of a screen
For activities, it mostly addresses the entire screen

We are placing importance in creating model classes:
- User.java
- Event.java
- Admin.java (extends user)
- Organizer.java (extends user)
- Facility.java

example way we could do github branches and handle merging
- everyone gets their own branch
- merge to backend/frontend-dev as often as needed
- merge the -dev branch to main only when the feature is done and stable

![image](https://github.com/user-attachments/assets/0d4e658c-c7d8-4c78-aaf2-87ed600db101)

# Works Assigned

We delegated work in between ourselves for Project part 3.

- Jen: Event.java
- Madelaine: User.java
- Jared:  Firebase
- Arib: Main Events and frontend
- Dric: Splash page
- Fairuz: TBD


***
Breakdown of what tasks could look like

### 1. **User Authentication & Personal Information Collection**

#### **Frontend**:
   - **US 01.02.01**: Build the sign-up screen where entrants provide personal information (name, email, and phone number).
   - **US 01.07.01**: Implement the UI for device-based identification to simplify the login process.

#### **Backend**:
   - **US 01.02.01**: Create backend endpoints (API) for submitting and storing user data in the database.
   - **US 01.07.01**: Set up authentication logic, integrating device-based identification (e.g., using Firebase Authentication with device credentials).

### 2. **Event Creation & QR Code Generation (Organizer)**

#### **Frontend**:
   - **US 02.01.01**: Develop the UI for organizers to create events (including form fields for event name, date, location, etc.).
   - **US 02.04.01**: Implement the interface for uploading an event poster.
   - **US 01.06.01** & **US 01.06.02**: Create the UI for entrants to scan QR codes to view event details and register. Use a library like ZXing for QR code scanning.
   - **US 02.01.03**: Design and build the UI for organizers to manage their facility profiles.

#### **Backend**:
   - **US 02.01.01**: Set up APIs for creating, storing, and managing events in the database.
   - **US 02.01.02**: Implement backend logic to store hash data of generated QR codes.
   - **US 02.04.01**: Handle the storage of uploaded event posters in the backend (e.g., using cloud storage).
   - **US 02.01.03**: Build APIs for facility profile management (e.g., add, update, delete).
   - **US 01.06.01** & **US 01.06.02**: Develop backend endpoints to retrieve event details and process registrations when QR codes are scanned.

### 3. **Waitlist Feature (Entrant and Organizer)**

#### **Frontend**:
   - **US 01.01.01** & **US 01.01.02**: Implement the UI for joining/leaving the waiting list. Design buttons and the flow to handle waitlist management.
   - **US 01.04.01** & **US 01.04.02**: Develop the UI for notifications (e.g., toast messages or alerts) when the entrant is chosen or not chosen.
   - **US 02.02.01**: Build the organizer’s interface to view the list of entrants on the waiting list.
   - **US 02.02.02**: Implement a map view (using libraries like Google Maps API) where organizers can see where entrants joined the event from.

#### **Backend**:
   - **US 01.01.01** & **US 01.01.02**: Set up endpoints for managing entrants in the waiting list (add/remove entrant from the list).
   - **US 01.04.01** & **US 01.04.02**: Implement backend logic to send notifications when entrants are chosen or not chosen from the waitlist.
   - **US 02.02.01**: Develop backend APIs to retrieve the list of entrants who joined the event.
   - **US 02.02.02**: Set up APIs to retrieve and store geographical data (location) when entrants join the waiting list.
   - **US 02.05.02**: Implement backend logic to sample a specified number of attendees from the waiting list.
   - **US 02.05.03**: Create APIs for replacing a previously selected entrant when an applicant cancels or rejects an invitation.

***


### Possible Implementation Order (Frontend and Backend Combined)

#### **Frontend Implementation Order**:
1. **User Authentication (Entrant)**:
   - US 01.02.01: Implement the sign-up form.
   - US 01.07.01: Integrate the UI for device-based login.

2. **Event Management (Organizer)**:
   - US 02.01.01: Develop the event creation screen for organizers.
   - US 02.04.01: Implement the UI for uploading event posters.
   - US 02.01.03: Build the facility profile management interface.
   - US 01.06.01 & US 01.06.02: Implement QR code scanning and event detail/registration screens for entrants.

3. **Waitlist Feature (Entrant and Organizer)**:
   - US 01.01.01 & US 01.01.02: Develop the waitlist management interface for entrants.
   - US 01.04.01 & US 01.04.02: Create UI for notifications when chosen or not chosen.
   - US 02.02.01: Build the interface for organizers to view the waiting list.
   - US 02.02.02: Implement the map view for organizers to visualize entrant locations.

#### **Backend Implementation Order**:
1. **User Authentication (Entrant)**:
   - US 01.02.01: Set up APIs for user registration and storing data.
   - US 01.07.01: Integrate authentication logic using device credentials.

2. **Event Management (Organizer)**:
   - US 02.01.01: Develop backend APIs for event creation and QR code generation.
   - US 02.01.02: Implement logic for storing QR code hash data.
   - US 02.04.01: Set up cloud storage for event posters.
   - US 02.01.03: Build backend APIs for managing facility profiles.
   - US 01.06.01 & US 01.06.02: Create endpoints to retrieve event details and register entrants using QR codes.

3. **Waitlist Feature (Entrant and Organizer)**:
   - US 01.01.01 & US 01.01.02: Implement backend endpoints for managing the waitlist.
   - US 01.04.01 & US 01.04.02: Develop notification logic for chosen/not chosen entrants.
   - US 02.02.01: Set up APIs to retrieve entrants on the waiting list.
   - US 02.02.02: Implement APIs for storing and retrieving geographical data.
   - US 02.05.02: Add sampling logic for selecting attendees from the waitlist.
   - US 02.05.03: Develop the replacement logic for when applicants cancel or reject.