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

## NotificationService
| Responsibility                             | Collaborator |
| ------------------------------------------ | ------------ |
| Send notifications to a list of recipients | Organizer    |
| Log all sent notifications                 | Admin        |

## ProfileFragment
| Responsibility | Collaborator |
| -------------- | ------------ |
| Display user profile information (name, email, username, phone) | FirebaseAuth, FirebaseUser, FirebaseFirestore |
| Handle guest vs registered user UI flows | LoginActivity, NavHostFragment |
| Navigate to Settings or Logout | SettingsFragment, LoginActivity |
| Observe profile data updates from ViewModel | ProfileViewModel |

## SettingsFragment
| Responsibility | Collaborator |
| -------------- | ------------ |
| Edit and validate user profile information (name, username, email, phone) | FirebaseAuth, FirebaseUser, FirebaseFirestore |
| Save updated profile to Firestore | FirebaseFirestore |
| Delete user account with re-authentication | FirebaseAuth, FirebaseUser, LoginActivity |
| Show error messages and Toasts for feedback | User Interface |

## ProfileViewModel
| Responsibility | Collaborator |
| -------------- | ------------ |
| Provide LiveData<String> for UI observation | ProfileFragment |
| Hold and update user profile data | FirebaseFirestore (future) |

## MainActivity
| Responsibility | Collaborator |
| -------------- | ------------ |
| Determine user type (guest, entrant, organizer, admin) | FirebaseAuth, FirebaseUser, FirebaseFirestore |
| Configure bottom navigation and navigation graph per role | BottomNavigationView, NavController |
| Handle guest user flow | LoginActivity |
| Handle registered user flow (entrant/admin/organizer) | Firestore users collection |

## AdminActivity
| Responsibility | Collaborator |
| -------------- | ------------ |
| Serve as entry point for admin | BottomNavigationView, Admin fragments |
| Manage navigation between admin fragments (events, profiles, notifications, images) | NavController |
| Connect admin fragments to underlying app logic | Event, Organizer, User models |

## OrganizerActivity
| Responsibility | Collaborator |
| -------------- | ------------ |
| Serve as entry point for organizers | BottomNavigationView, Organizer fragments |
| Manage navigation between organizer fragments (Events, Profile) | NavController |
| Handle bottom navigation setup and ActionBar | NavigationUI, AppBarConfiguration |

## EditProfileFragment (Organizer)
| Responsibility | Collaborator |
| -------------- | ------------ |
| Edit organizer profile details | FirebaseAuth, FirebaseFirestore |
| Save profile updates | FirebaseFirestore |
| Cancel edits and navigate back | Navigation |

## Guest
| Responsibility                                   | Collaborator                     |
| ------------------------------------------------ | -------------------------------- |
| View public event feed                           | Feed, EventDetail                |
| Access basic navigation (Home, Notifications, Profile) | BottomNavigationView, MainActivity |
| View profile with limited info (no edit)        | ProfileFragment                  |
| Navigate to login screen to create account      | LoginActivity                    |
| Scan QR codes to view event details             | QRCodeReader, EventDetail        |
| Receive guest-specific instructions or tips     | ProfileFragment, PoolingSystem   |

## GuestProfileFragment
| Responsibility                                  | Collaborator                     |
| ----------------------------------------------- | -------------------------------- |
| Display limited profile info for guest users   | TextView, FirebaseAuth           |
| Hide registered-user features (Settings, Logout) | Button, Group                   |
| Provide button to navigate to LoginActivity    | LoginActivity                    |
| Explain how app works or pooling system works  | PoolingSystem                    |

## GuestNavigation
| Responsibility                                  | Collaborator                     |
| ----------------------------------------------- | -------------------------------- |
| Set up navigation graph for guest users        | NavController, BottomNavigationView |
| Show only guest-accessible fragments           | MainActivity, Feed, ProfileFragment |
| Prevent access to organizer/admin features     | AdminActivity, OrganizerActivity |
| Handle default guest fallback if no user logged in | FirebaseAuth, MainActivity       |

## FirebaseAuth
| Responsibility                                      | Collaborator                      |
| --------------------------------------------------- | --------------------------------- |
| Authenticate users (login, logout, register)       | LoginActivity, ProfileFragment, SettingsFragment |
| Provide current user info                           | MainActivity, ProfileFragment     |
| Handle re-authentication for sensitive actions     | SettingsFragment                  |
| Support guest user login                            | MainActivity, ProfileFragment     |
| Delete user accounts                                | SettingsFragment                  |

## FirebaseUser
| Responsibility                                      | Collaborator                      |
| --------------------------------------------------- | --------------------------------- |
| Represent authenticated user                        | FirebaseAuth, ProfileFragment     |
| Provide unique UID for database references         | Firestore, SettingsFragment       |
| Provide email and password for re-authentication   | SettingsFragment                  |
| Access user properties (name, email, phone)       | SettingsFragment, ProfileFragment |

## FirebaseFirestore
| Responsibility                                      | Collaborator                      |
| --------------------------------------------------- | --------------------------------- |
| Store and retrieve collections and documents       | Users, Organizers, Events, Waitlist, AttendanceList |
| Provide real-time updates via snapshot listeners   | ProfileFragment, EditProfileFragment |
| Support CRUD operations for user and event data    | SettingsFragment, EditProfileFragment, EventDetail |
| Support role-based access and retrieval            | MainActivity, AdminActivity, OrganizerActivity |
| Delete documents or collections                    | SettingsFragment, Admin           |

