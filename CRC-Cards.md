# CRC-card

## PoolingSystem
| Responsibility                                              | Collaborator      |
| ----------------------------------------------------------- | ----------------- |
| Select a random N number of entrants from the waitlist      | Waitlist          |
| Set list of selected entrants                               | Entrant           |
| Set list of unselected entrants                             | Entrant           |
| Get list of selected entrants                               | Entrant           |
| Get list of unselected entrants                             | Entrant           |
| Replace a selected entrant with a random unselected entrant | Waitlist, Entrant |
| Give detail on how PoolingSystem works to Entrants          | Entrant           |


## Waitlist
| Responsibility                                | Collaborator        |
| --------------------------------------------- | ------------------- |
| Maintain a list of entrants                   | Entrant             |
| Notify entrants about selection status        | NotificationService |
| Add entrant to the waitlist                   | Entrant             |
| Remove entrant from the waitlist              | Organizer           |
| Retrieve list of all entrants in the waitlist | Organizer           |
| Replace a selected entrant when a slot opens  | PoolingSystem       |



## AttendanceList
| Responsibility                           | Collaborator        |
| ---------------------------------------- | ------------------- |
| Maintain a list of attendees             | Attendee            |
| Notify attendees about event updates     | NotificationService |
| Add attendee to the attendance list      | Attendee            |
| Remove attendee from the attendance list | Organizer           |
| Retrieve list of all attendees           | Organizer           |
 

## Attendee
## Extends Entrant
| Responsibility             | Collaborator   |
| -------------------------- | -------------- |
| Attend an event            | Event          |
| Unregister from attendance | AttendanceList |



## QRCodeGenerator
| Responsibility                  | Collaborator |
| ------------------------------- | ------------ |
| Generate a QR code for an event | Event        |
| Link QR code to event details   | EventDetail  |



## QRCodeReader
| Responsibility                             | Collaborator    |
| ------------------------------------------ | --------------- |
| Scan and decode QR codes                   | QRCodeGenerator |
| Navigate to the corresponding event detail | EventDetail     |



## Organizer
| Responsibility                                       | Collaborator             |
| ---------------------------------------------------- | ------------------------ |
| Create a new event                                   | Event                    |
| Update event details (description, parameters, etc.) | Event                    |
| Send notifications to entrants in the waitlist       | NotificationService      |
| Remove an entrant from the waitlist                  | Waitlist                 |
| Remove an attendee from the attendance list          | AttendanceList           |
| View entrant and attendee lists                      | Waitlist, AttendanceList |
| Export the final list of entrants                    | Waitlist                 |


## Admin
| Responsibility                              | Collaborator        |
| ------------------------------------------- | ------------------- |
| View logs of notifications sent to entrants | NotificationService |
| Remove events                               | Event               |
| Remove organizer profiles                   | Organizer           |
| Browse events and profiles                  | Event, Organizer    |
| Manage uploaded images (browse/remove)      |                     |


## Feed
| Responsibility                                | Collaborator |
| --------------------------------------------- | ------------ |
| Display details of events with open waitlists | EventDetail  |
| Filter events by availability                 | Entrant      |
| Filter events by interests                    | Entrant      |


## Entrant
| Responsibility                                           | Collaborator           |
| -------------------------------------------------------- | ---------------------- |
| Join a waitlist                                          | Waitlist               |
| Leave a waitlist                                         | Waitlist               |
| Accept or decline event invitation                       | RegisteredHistoryEvent |
| View personalized event feed                             | Feed                   |
| Receive notifications about selection results            | NotificationService    |
| Rejoin the waitlist if previously unselected             | Waitlist               |
| View event details by scanning QR code                   | QRCodeReader           |
| Sign up from event details page                          | Event                  |
| Get Information on how the pooling system works          | PoolingSystem          |
| Provide personal information (name, email, phone number) |                        |
| Update or delete personal information                    |                        |
| Delete account                                           |                        |


## Event
| Responsibility                                       | Collaborator   |
| ---------------------------------------------------- | -------------- |
| Display event preview                                | Organizer      |
| Store event data (name, time, place, capacity, etc.) | EventDetail    |
| Maintain associated waitlist                         | Waitlist       |
| Maintain attendee count                              | AttendanceList |


## EventDetail
| Responsibility              | Collaborator |
| --------------------------- | ------------ |
| Display full event details  | Event        |


## RegisteredHistoryEvent
| Responsibility                          | Collaborator |
| --------------------------------------- | ------------ |
| Store registration history for entrants | Entrant      |
| Retrieve list of past registered events | Event        |


## notificationService
| Responsibility                             | Collaborator |
| ------------------------------------------ | ------------ |
| Send notifications to a list of recipients | Organizer    |
| Log all sent notifications                 | Admin        |


