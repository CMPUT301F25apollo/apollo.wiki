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


# UML Diagram for Entrant (Not finished)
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


class MainActivity {
    - binding : ActivityAdminBinding
    - onCreate(Bundle) : void
    - setupNavController() : void
    + onSupportNavigateUp() : void
}

MainActivity --|> AppCompatActivity
MainActivity --> "1" ActivityAdminBinding
MainActivity --> "1" BottomNavigationView
MainActivity --> "1" AppBarConfiguration
MainActivity --> "1" NavController
MainActivity--> Navigation : findNavController()
MainActivity --> NavigationUI : setupActionBarWithNavController()
MainActivity --> NavigationUI : setupWithNavController()




class EventDetailsFragment {
    - db : FirebaseFirestore
    - mAuth : FirebaseAuth
    - textEventTitle : TextView
    - textEventDescription : TextView
    - textEventSummary : TextView
    - loginText : TextView
    - textWaitlistCount : TextView
    - buttonJoinWaitlist : Button
    - backButton : ImageButton
    - eventPosterImage : ImageView
    - eventId : String
    - uid : String
    - pendingData : HashMap<String, Object>
    - fusedLocationClient : FusedLocationProviderClient
    - buttonGetLocation : Button
    - state : State
    - hasRegistered : Boolean
    - hasInvited : Boolean
    - hasWaiting : Boolean
    - isGeolocation : Boolean

    + onCreateView(inflater: LayoutInflater, container: ViewGroup, savedInstanceState: Bundle) : View
    - loadEventDetails(eventId: String) : void
    - observeUserEventState() : void
    - recalcState(registered: Boolean, invited: Boolean, waiting: Boolean) : void
    - getUserLocation(callback: LocationCallback) : void
    + onRequestPermissionsResult(requestCode: int, permissions: String[], grantResults: int[]) : void
    - wireJoinLeaveAction() : void
    - waitlistRef() : DocumentReference
    - listenToWaitlistCount(eventId: String) : void
    - renderButton() : void
    - setLoading(loading: boolean) : void
    - toast(message: String) : void
    - showQrCodeModal() : void
    - generateQRCode(data: String) : Bitmap

}

EventDetailsFragment --|> Fragment
EventDetailsFragment --> "1" FirebaseFirestore
EventDetailsFragment --> "1" LinearLayout
EventDetailsFragment --> "1" TextView
EventDetailsFragment --> "uses" Glide
EventDetailsFragment --> "uses" NavController
EventDetailsFragment --> "uses" NavHostFragment
EventDetailsFragment --> "uses" AlertDialog


class FilterFragment {
    - prevOpen : boolean
    - prevClosed : boolean

    + onCreateView(inflater: LayoutInflater, container: ViewGroup, savedInstanceState: Bundle) : View
}







class HomeFragment {
        - showOpen : boolean
        - showClosed : boolean
        - db : FirebaseFirestore
        - eventsContainer : LinearLayout
        - allEvents : List<Event>

        + onCreateView(inflater: LayoutInflater, container: ViewGroup, savedInstanceState: Bundle) : View
        - loadEventsFromFirestore() : void
        - filterEvents(showOpen: boolean, showClosed: boolean) : void
    }

    class Event {
        - isOpen : boolean
        - isClosed : boolean
        - view : View

        + Event(title: String, location: String, isOpen: boolean, isClosed: boolean, view: View)
        + isOpen() : boolean
        + isClosed() : boolean
        + getView() : View
    }

    HomeFragment --> "0..many" Event : contains


    class HomeViewModel {
        - mText : MutableLiveData<String>

        + HomeViewModel()
        + getText() : LiveData<String>
    }

    HomeFragment --> HomeViewModel : uses
    



class QrScannerFragment {

        -- UI Components --
        - previewView : PreviewView

        -- Data --
        - db : FirebaseFirestore
        - isProcessing : boolean
        - requestPermissionLauncher : ActivityResultLauncher<String>

        -- Lifecycle --
        + onCreateView(inflater: LayoutInflater, container: ViewGroup, savedInstanceState: Bundle) : View

        -- Camera & Scanning --
        - startCamera() : void
        - bindCamera(cameraProvider: ProcessCameraProvider) : void
        - handleScannedCode(rawValue: String) : void
    }

    class FirebaseFirestore
    class PreviewView
    class ProcessCameraProvider
    class BarcodeScanner
    class NavController

    QrScannerFragment --> FirebaseFirestore : uses
    QrScannerFragment --> PreviewView : controls
    QrScannerFragment --> ProcessCameraProvider : starts camera
    QrScannerFragment --> BarcodeScanner : scans QR
    QrScannerFragment --> NavController : navigates


@enduml
```


