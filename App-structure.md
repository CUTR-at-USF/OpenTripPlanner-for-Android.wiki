# Packages

* `"base"`: holds the activities that compound the app along with the  "Application" class that holds all internal constants and the selected server.
* `fragments`: core fragments, used to handle the UI and callbacks from other activities or tasks.
* `listeners`: interfaces to define the handlers and callbacks for activities, fragments and tasks intercommunication.
* `maps`: utility class to retrieve custom tiles for Maps API V2
* `model`: classes to represent the main objects used by app which have certain correspondences with the OTP back-end objects.
* `pois`: common interface to allow upper classes to use indifferently point-of-interest search (or simply geocoding/inverse geocoding) from different providers. Also contains implementations for Nominatim and Google Places.
* `sqlite`: manage all the connectivity to the database, db is used to store the servers list in the device.
* `tasks`: asynchronous tasks to perform request to external servers and don't block UI. They work with defined listener to allow callbacks from the classes that start them.
* `util`: different utils and helpers. Location functions, date&time utilities, deserialization of server responses (with jackson), organization of server received information, UI custom components and UI custom dialogs.





# Classes
The more important classes of this Android app are the Activities, Fragments and Asynchronous Tasks.

## Activities 
Following Android recent guidelines this app uses fragments, so the activities don't hold the most part of the app but are still very important for inter communication (well, `SettingsActivity` is really more than that, but is not possible to use a Fragment for this and maintain actual level of backwards compatibility).



### `My Activity`

This is the core activity of the app, where resides the most part of the app's logic, `MainFragment`, will be attached to this activity.

Is used for intercommunication in between Fragments attached to it (is not a good practice to have direct Fragments communication) and activities (also external activities that will be requested with an intent).

To handle all of this intercommunication uses different mechanisms:
1. Implements a listener for communicate the basic UI Fragments `MainFragment` and `DirectionListFragment`.
2. In `onActivityResult` retrieve information form received intents and makes necessary calls.
3. Provides public functions to call `MainFragment` methods (this activity will always retrieve and instance of that fragment).




### `SettingsActivity`

Holds all the functionality related to the settings menu. Some of the logic is provided by the SDK as it extends PreferenceActivity. As was said before [PreferenceFragment](http://developer.android.com/reference/android/preference/PreferenceFragment.html) is not used to allow maintain compatibility with Froyo (API level 8).

Contains the handlers for settings values changes. Some important functionality here is for the case when the "custom server URL" is changed, when it makes a call to an Asynchronous task (AsyncTask classes in Android) to directly check if it's correct to avoid a non working server to be set, so also have a callback to retrieve task information. 

Some complex callbacks are directly  in `MainFragment` because it uses the listener for `SharedPreferences` change, that is triggered when a preference is changed. Also in some cases information is added to the intent that will receive `MyActivity` to call from there `MainFragment` if the action can't be directly related to a preference change.





### Fragments 
Hold the basic functionality of the app with all the work related to the UI and the app's logic. 

### `MainFragment`

This fragment corresponds with the principal view of the UI with the map, start/end text boxes and main screen UI buttons.

The main functions here are to control UI listeners and callbacks from asynchronous tasks, `SettingsActivity` (can be through `MyAcitivty`), `DateTimeDialog` (through `MyAcitivty`), Maps API V2 (connection and behavior ones) and asynchronous tasks. 

Most of the information obtained from the server will be updated and displayed here and the information for the requests to external servers and triggers for them are located here. Also this is the entry point to the app and all other screens will come from here (settings with `SettingsActivity` and step-by-step directions with `DirectionListFragment`) and finally return here.

As this class stores most of the app information it take cares of save and restore everything on app restarts.

### `DirectionListFragment`

Activates and manages the step-by-step directions. 

This class needs to obtain the route information from the `MainFragment` and also passes back information if the "selected itinerary" is changed which is the only mutable information here. This intercommunication is through the `OnFragmentListener` that is implemented by `MyActivity`, obtaining this way all the itineraries and the index of the selected one.

This class uses some custom components to have a functional UI that are in `util` package:
- `ExpandableListFragment`: base class for `DirectionListFragment` which contains UI specific features for the fragment.
- `DirectionExpandableListAdapter`: utility class that manages each step of information in the itinerary list.
