# Class diagram
## Admin
<img width="1780" height="3920" alt="admin" src="https://github.com/user-attachments/assets/8dc42160-1dde-4500-979a-e83ab47f9703" />


### Admin PLant UML code 

```
@startuml
top to bottom direction
skinparam defaultTextAlignment center
skinparam wrapWidth 200
skinparam linetype ortho
skinparam classAttributeIconSize 0
hide empty members



class AppCompatActivity
class Fragment


class AdminActivity {
    - binding : ActivityAdminBinding
    + onCreate(Bundle) : void
    + onSupportNavigateUp() : boolean
}

AdminActivity --|> AppCompatActivity
AdminActivity --> "1" ActivityAdminBinding
AdminActivity --> "1" BottomNavigationView
AdminActivity --> "1" AppBarConfiguration
AdminActivity --> "1" NavController
AdminActivity --> Navigation : findNavController()
AdminActivity --> NavigationUI : setupActionBarWithNavController()
AdminActivity --> NavigationUI : setupWithNavController()



class EventsFragment {
    - db : FirebaseFirestore
    - eventsContainer : LinearLayout
    - allEvents : List<Event>
    - searchInput : TextView
    + onCreateView(...) : View
    - loadEventsFromFirestore() : void
    - filterEvents(String) : void
    - showDeleteConfirmationDialog(String, View, String) : void
    - deleteEvent(String, View) : void
}

EventsFragment --|> Fragment
EventsFragment --> "1" FirebaseFirestore
EventsFragment --> "1" LinearLayout
EventsFragment --> "1" TextView
EventsFragment --> "uses" Glide
EventsFragment --> "uses" NavController
EventsFragment --> "uses" NavHostFragment
EventsFragment --> "uses" AlertDialog

class Event {
    - id : String
    - title : String
    - posterUrl : String
    + getId() : String
    + getTitle() : String
    + getPosterUrl() : String
}

EventsFragment *-- "1..*" Event


class ImagesFragment {
    - db : FirebaseFirestore
    - imagesContainer : LinearLayout
    + onCreateView(...) : View
    - loadImages() : void
    - showDeleteDialog(String, View) : void
    - deleteImage(String, View) : void
}

ImagesFragment --|> Fragment
ImagesFragment --> "1" FirebaseFirestore
ImagesFragment --> "1" LinearLayout
ImagesFragment --> "uses" Glide
ImagesFragment --> "uses" AlertDialog
ImagesFragment --> "uses" Toast
ImagesFragment --> "uses" QueryDocumentSnapshot


class NotificationsFragment {
    + onCreateView(...) : View
}

NotificationsFragment --|> Fragment
NotificationsFragment --> View
NotificationsFragment --> LayoutInflater
NotificationsFragment --> ViewGroup
NotificationsFragment --> Bundle


class ProfilesFragment {
    - db : FirebaseFirestore
    - profilesContainer : LinearLayout
    - searchInput : EditText
    - allProfiles : List<DocumentSnapshot>
    + onCreateView(...) : View
    - loadProfiles() : void
    - addProfileCard(DocumentSnapshot) : void
    - showDeleteConfirmation(DocumentSnapshot, View) : void
    - deleteProfile(DocumentSnapshot, View) : void
    - setupSearchBar() : void
    - filterProfiles(String) : void
}

ProfilesFragment --|> Fragment
ProfilesFragment --> "1" FirebaseFirestore
ProfilesFragment --> "1" LinearLayout
ProfilesFragment --> "1" EditText
ProfilesFragment --> "1..*" DocumentSnapshot
ProfilesFragment --> "uses" AlertDialog
ProfilesFragment --> "uses" Toast
ProfilesFragment --> "uses" TextWatcher

@enduml
```


