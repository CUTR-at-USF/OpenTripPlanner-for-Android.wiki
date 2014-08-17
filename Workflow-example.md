## Application start
Chain of events that occur on app loading without user interaction.



<img align="right" width="200"  hspace="5" vspace="5"  src="https://googledrive.com/host/0B-CT_8JPFXYxendsLUlNdmhwRWs/Screenshot_2013-09-21-20-44-46.png"/>

### Interface initialization

On app start, the UI for the `MainFragment` is created inflating the correspondent XML files and setting the listeners for the buttons, gestures and map. Before adding the listeners to the map, the map should be retrieved, this can fail because [Play Services are not correctly configured in the device] (http://developer.android.com/google/play-services/setup.html#ensure). 

If this fails all UI interface is disabled with `setEnabled` method for all button views and disabling the options menu and an intent is send to Goolge Play services that will a display a dialog to update the services. Also in the blank a map a button will appear to make the update. When the app returns to foreground (presumably coming for a successful installation of Play Services) the map is retrieved again and if this is done OK all gets re-enabled. This way the app never is in a failure state.



### Set previously selected server

Selected server on last app usage is retrieved from the database and the bounds are drawn in the map. Map is centered to the center of the selected server.



### Map initialization

Previously selected tiles are restored to the map and max zoom level is set to avoid problems zooming too much with custom tiles.



### Restoring state

At this point the previous state of the app if is not a fresh start is restored. This is performed with  [saved Instance bundle] (http://developer.android.com/training/basics/activity-lifecycle/recreating.html#RestoreState) received in onActivityCreated, if this bundle is null it means that is a fresh start and a field that allows the rest of the app to be aware of this is set.



### Connection of the Location Client

Note that this part will be repeated each time the app is stopped and then is resumed and comes from the background again, because the client is disconnected in onStop and connected back in onStart method, part of the [Android lifecycle] (http://developer.android.com/guide/components/fragments.html#Lifecycle).

* A connection to LocationClient is requested in OnStart method of the fragment, setting this fragment to receive the callbacks derived from the connection.

* OnConnectionFailed method will be activated if the connection fails, an intent to Play Services will be sent and that activity will take care of the problem. 

* OnConnected method will be triggered on a normal execution. This method can behave of several ways depending on what is the state of the app:

    * No server is selected: `ServerSelector` task will be always executed and will try to autodetect a server if the preference is checked and a valid user's location is obtained.

    * Server is selected and autodetect is enabled:
        * User not in server bounds and clearly changed his position or it's the first time that the server is trying to be detected, hence last position checked for servers is null: the app will try to autodetect a server.
       * Otherwise: `ServerSelector` task won't be triggered because will be a pointless disruption for the user.

   * Server is selected and autodetect is disabled. In this case this will be only executed at first start because if the server is not changing there is no point in changing the camera from the position set by the user. First start is detect checking if [saved Instance bundle] (http://developer.android.com/training/basics/activity-lifecycle/recreating.html#RestoreState) is null.
        *  User in server bounds: camera will be moved to user's location so he will see his location in the map (it's marked as a blue dot/arrow and [provided by Maps APi] (http://developer.android.com/reference/com/google/android/gms/maps/GoogleMap.html#setMyLocationEnabled(boolean)).
        * User not in server bounds: camera will be centered in server center and a marker will be set to this center to be set as default start location. This way the user can directly move the marker and will not have as default start a location an useless, for him, "MyLocation".        



## Parameters setting
The main parameters to be set are start/end location, date & time to travel and travel mode & type. 

### Start/end location
There are three different ways to do this:

#### Enter some text to the text boxes.
1. User starts typing.
2. A listener for the text box detects that the text has been changed and sets a field to inform of this for the correspondent text box. There is another field to don't trigger this process if the text box was changed by the app.
3. The user finish typing hence he clicks in the other text box (or changes the focus in an other way) or presses done button. `Task
4. Geocoding is triggered for the text contents.
5. Geocoding result are obtained, `GeocodingTask` has finished his exection and passes the control to the callback class that were passed, `MainFragment`:
    * More than one result: before the task passes the control launches a dialog showing all the locations to select the preferred location. Once is selected last location is passed to the `MainFragment`.
    * No results: an empty list will be passed to the callback.
    * One result : obtained address is passed to the `MainFragment` through the callback.
6. Callback for geocoding is executed. If there were no result an error message is shown, otherwise:
    * Sets the start/end location field.
    * Sets the text box to display the result to the user.
    * Adds, moves the marker to the new position.
    * Camera is centered to the new location or to an area to fit start and end locations if is not the first location entered.

<img align="center" width="200"  hspace="5" vspace="5"  src="https://googledrive.com/host/0B-CT_8JPFXYxendsLUlNdmhwRWs/Screenshot_2013-09-22-23-13-12.png"/>
<img align="center" width="200"  hspace="5" vspace="5"  src="https://googledrive.com/host/0B-CT_8JPFXYxendsLUlNdmhwRWs/Screenshot_2013-09-22-23-13-53.png"/>
<img align="center" width="200"  hspace="5" vspace="5"  src="https://googledrive.com/host/0B-CT_8JPFXYxendsLUlNdmhwRWs/Screenshot_2013-09-22-23-13-59.png"/>

#### Choose a point from the map.
1. User taps or long taps in the map:
    * Tap: a marker will be set for the text box that has the focus.
    * Long tap: we can choose between start/end marker
2. The app receives the marker position.
    * Marker is inside bounds, marker is set:
        * Selected marker is moved or added to the selected location.
        * Text box location is updated to marker coordinates.
        * A toast is displayed to inform the user.
        * Preference key to control if "MyLocation" is set as origin or destination is disabled if necessary.
        * If preference key of "Intelligent Markers" is set to enable, reverse-geocoding will be triggered to the position of the marker.
    * Marker is outsutide bounds: an error toast is displayed.  
3. If geocoding was requested:
    * Geocoding result is closer than a defined constant to marker coordinates: result is accepted.
        * Marker is moved to the received location.
        * Location start/end field is updated.
        * Text box is updated to the received address.
    * Geocoding result is not close enough: result not accepted:
        * Whatever, text box is updated with "Marker close to [geocoding result]", although geocoding location want be used.

<img align="center" width="200"  hspace="5" vspace="5"  src="https://googledrive.com/host/0B-CT_8JPFXYxendsLUlNdmhwRWs/Screenshot_2013-09-22-23-29-25.png"/>
<img align="center" width="200"  hspace="5" vspace="5"  src="https://googledrive.com/host/0B-CT_8JPFXYxendsLUlNdmhwRWs/Screenshot_2013-09-22-23-29-40.png"/>
<img align="center" width="200"  hspace="5" vspace="5"  src="https://googledrive.com/host/0B-CT_8JPFXYxendsLUlNdmhwRWs/Screenshot_2013-09-22-23-29-45.png"/>
<img align="center" width="200"  hspace="5" vspace="5"  src="https://googledrive.com/host/0B-CT_8JPFXYxendsLUlNdmhwRWs/Screenshot_2013-09-22-23-38-00.png"/>  



#### Select an item from the popup menu of the text boxes
Three options can be selected:

* Current location: travel from user's current location obtained from Location Client.
    * User's location is not available: no changes will be performed 

* Contact address: and intent is sent requesting the system contact's app all contacts with an address set.
    * If a contact is selected `MyActivity`, as is the attached activity, will handle the situation in its `onActivityResult` method:
         * Address will be set as text box contents.
         * Geocoding will be triggered to obtain the location for that address (using the task and same procedure previously described).

* Point on map: text box whose menu was clicked is selected and a helping message is set as text box hint. Then a point will be added following the use case of the previous section.

<img align="center" width="200"  hspace="5" vspace="5"  src="https://googledrive.com/host/0B-CT_8JPFXYxendsLUlNdmhwRWs/Screenshot_2013-09-22-23-45-09.png"/>
<img align="center" width="200"  hspace="5" vspace="5"  src="https://googledrive.com/host/0B-CT_8JPFXYxendsLUlNdmhwRWs/Screenshot_2013-09-22-23-45-20.png"/> 
<img align="center" width="200"  hspace="5" vspace="5"  src="https://googledrive.com/host/0B-CT_8JPFXYxendsLUlNdmhwRWs/Screenshot_2013-09-22-23-47-25.png"/>  


### Date & time
Date and time are set in a dialog that is triggered by a "clock" button in the main UI. This dialog is implemented by a Fragment class, following latest Android guidelines, called `DateTimeDialog`.

The UI consists in two [pickers] (http://developer.android.com/guide/topics/ui/controls/pickers.html) to choose date and time and a [spinner] (http://developer.android.com/guide/topics/ui/controls/spinner.html) to choose whether the desired date will be used to set the arrival or the departure time.

#### Diagram

![Date and time detailed] (https://docs.google.com/drawings/d/1mItBgL4DqQw47G2Lq6pHNdjP92bN6BcGtD8DB1qN45g/pub?w=1127&h=826)

#### Detailed explanation

1. User clicks on the button.

2. App listener for the button, which is located in `MainFragment`, is called:
    * Fragment is created removing previous instances if any.
    * A bundle is attached to the new fragment to pass the initial hour. This is used to display the dialog next time with the date&time the user has entered, because it is store in `MainFragment`. Firs time will be actual time.

3. Method to show the [Dialog Fragment] (http://developer.android.com/reference/android/app/DialogFragment.html) is called, passed control flow.

4. DateTimeDialog initializes the date and time to the values of the bundle. Received date and time are also used to set the minimum date to choose. 

5. Dialog is shown to the user.

6. User uses controls to select the preferred date and time.

7. User press OK.

8. DateTimeDialog OK button listener receives the signal:
    * Retrieves the data from the pickers and the spinner.
    * Obatins the activity `MyActivity` for intercommunication with the other fragment and calls the public method of the activity `onDateComplete`.

9. `MyActivity` calls `onDateComplete` in the callback class that was defined previously `MainFragment`.

10. `MainFragment` sets the fields that hold date, time and arriveBy value of the spinner. This values will be used to initialize next time `DateTimeDialog` and to be included in the request when it's triggered.

<img align="center" width="200" hspace="5" vspace="5"  src="https://googledrive.com/host/0B-CT_8JPFXYxendsLUlNdmhwRWs/Screenshot_2013-09-23-00-15-46.png"/>
<img align="center" width="200"  hspace="5" vspace="5"  src="https://googledrive.com/host/0B-CT_8JPFXYxendsLUlNdmhwRWs/Screenshot_2013-09-23-00-06-01.png"/>
<img align="center" width="200"  hspace="5" vspace="5"  src="https://googledrive.com/host/0B-CT_8JPFXYxendsLUlNdmhwRWs/Screenshot_2013-09-23-00-06-07.png"/>



### Travel mode & type
This parameters are grouped in a [drawer layout] (http://developer.android.com/reference/android/support/v4/widget/DrawerLayout.html) which is a fairly used solution in Android nowadays as an elegant way of maximize space for the main interface, in this case the map.

This drawer is open if the user makes the gesture of sliding from the edge of the device screen or presses the handle in the bottom left. To allow normal dismissing of the drawer on press back button, a listener is implemented to release focus from text boxes when drawer is opened, hence the focus passes to the clickable drawer.

* Trip type: a [listview] (http://developer.android.com/guide/topics/ui/layout/listview.html) is used to present this parameter and save the state of the preference. When the request is processed selected value is retrieved from the listview.
The values offered by this list are dependent to the travel mode, as there are different optimizations by travel mode, as bike custom optimization.
A listener is implemented to detect when the custom optimization for bike is selected to enable/disable bike parameters.

* Travel mode: also managed by a listview, this time also a listener is necessary to change the optimization type accordingly with the travel mode selected.


* Bike options: this was a challenging part because there is no component in Android similar to the [bike triangle] (https://github.com/openplans/OpenTripPlanner/wiki/Bike-Triangle) present in the web interface.

    * To manage this there is a full layout on the low part of the drawer composed by a title bar, tags to better understand the bar and a custom seek bar with range support.

    * This part was challenging, because the addition of the values for the three parameters should be always one, and there is also no easy way to relate different seekbars in Android (also we should decide which one to move). The final solution was to use a seekbar intended to choose a range of values to a different function with the help of custom colors for each interval. Thanks to the creators of this [range-seek-bar] (https://code.google.com/p/range-seek-bar/) and to the user who added [colors support] (https://code.google.com/p/range-seek-bar/issues/detail?id=12) which is the version used.
The only changes made to this last version is a trivial function to change the bar colors while the bar is initialized. This is the only way to show the bar as faded when is disabled, because it does not have XML support, to add colors to enable/disable state.

    * The seekbar is connected through a callback to the `MainFragment` and when the values are updated they are registered to a field to use them later on in the request.

<img align="center" width="200"  hspace="5" vspace="5"  src="https://googledrive.com/host/0B-CT_8JPFXYxendsLUlNdmhwRWs/Screenshot_2013-09-22-21-43-04.png"/>
<img align="center" width="200"  hspace="5" vspace="5"  src="https://googledrive.com/host/0B-CT_8JPFXYxendsLUlNdmhwRWs/Screenshot_2013-09-22-21-43-15.png"/>
<img align="center" width="200"  hspace="5" vspace="5"  src="https://googledrive.com/host/0B-CT_8JPFXYxendsLUlNdmhwRWs/Screenshot_2013-09-22-21-43-23.png"/>

## Request
There are two different ways to trigger geocoding, pressing "done" button in the sliding keyboard when the end location is entered or pressing the "plan trip" button (actually with a magnifying glass icon). In the first case geocoding will be processed if is needed running `OTPGeocoding` task and running the request when the callback for the geocoding result is activated, only if this callback receives a valid result.

#### Diagram

![Trip request detailed] (https://docs.google.com/drawings/d/1uLA8o69KI80dPV-VxmEesuVs5eBaT9jj5uqt4lKVYH0/pub?w=1127&h=887)

#### Detailed explanation

1. User taps on UI button for plan trip.

2. `MainFragment` callback is activated: If an old route is drawn in the map it's removed.
    * The process stops and user is informed of the failure if:
        * Start or end location are not set.
        * Both locations are the some (actually it only detects this if both are "MyLocation").
        * "MyLocation" is used but user's location can not be retrieved.

3. All parameters are gathered. And included in a `Request` object of the OTP backend through `opentripplanner-pojos` helper project. This class organizes introduced parameters so is more easy to retrieve them when the URL will be created and also shows all the possible parameters for a request. Parameters are obtained from:
    * Fields of `MainFragment`.
    * Travel mode and trip type that are directly obtained from the respective listviews.
    * Max walk distance and accessible routes are retrieved from the preferences, were are stored. 

4. A weak reference to the activity is obtained (because of the reasons explained in [task section of App structure] (https://github.com/CUTR-at-USF/OpenTripPlanner-for-Android/wiki/App-structure#asynchronous-tasks)) and `TripRequest` task is created and executed. Keyboard is hidden to have the map full screen as it's no longer needed.

5. `TripRequest` tasks creates a waiting dialog in `onPreExecute` method, before starting real execution to give the user feedback that the request has been started. 

6. `Request` object is used to create the actual URL for the request to the selected server and the task requests this URL.

7. A "JSON" object is obtained in response from the server.

8. Received object is mapped with Jackson to the `Response` class of `opentripplanner-pojos`. 
    * If there is an error with this mapping the exception will be captured and the user will be informed. In the last release of the app, normal trip panning errors ("as trip out of boundaries") are detected as this point as the actual Jackson configuration with `opentripplanner-pojos` can't make the mapping of the `PlannerError` class to have a detailed output of the error and triggers an exception.

9. Waiting dialog created in `onPreExecute` method is dismissed. 

10. If response was obtained correctly it's passed to the task callback and the task finishes it's execution.

11. `MainFragment` receives the callback:
    * [Itineraries] (http://opentripplanner.org/javadoc/0.9.2/org/opentripplanner/api/model/Itinerary.html)  and [legs] (http://opentripplanner.org/javadoc/0.9.2/org/opentripplanner/api/model/Leg.html) for them are analyzed and route values are stored.

12. Itineraries are passed to `FragmentListener` to make them available to other activities and fragments that use this listener (as the step-by-step directions).

13. Route is displayed in the UI:
    * Route is drawn to the map:
        * A polyline displaying all the route.
        * Mode markers to each mode of transport change informing of:
            * Transit segment: time of departure, head-sign of the transport and time of departure.
            * Connection walk/bike segment: where to go to pick the next transit medium and time and 
        * Map is centered and zoomed to just fit all the trip in the screen.
distance to get there.
    * Itineraries spinner from the bottom of the UI is filled with received itineraries.
    * Start/end location are copied to detach them from text boxes and remember origin and destination for the trip.


<img align="center" width="200"  hspace="5" vspace="5"  src="https://googledrive.com/host/0B-CT_8JPFXYxendsLUlNdmhwRWs/Screenshot_2013-09-22-21-42-00.png"/>
<img align="center" width="200"  hspace="5" vspace="5"  src="https://googledrive.com/host/0B-CT_8JPFXYxendsLUlNdmhwRWs/Screenshot_2013-09-22-21-42-06.png"/>
<img align="center" width="200"  hspace="5" vspace="5"  src="https://googledrive.com/host/0B-CT_8JPFXYxendsLUlNdmhwRWs/Screenshot_2013-09-22-21-42-21.png"/>
<img align="center" width="200"  hspace="5" vspace="5"  src="https://googledrive.com/host/0B-CT_8JPFXYxendsLUlNdmhwRWs/Screenshot_2013-09-22-21-42-28.png"/>
<img align="center" width="200"  hspace="5" vspace="5"  src="https://googledrive.com/host/0B-CT_8JPFXYxendsLUlNdmhwRWs/Screenshot_2013-09-22-21-42-34.png"/>
<img align="center" width="200"  hspace="5" vspace="5"  src="https://googledrive.com/host/0B-CT_8JPFXYxendsLUlNdmhwRWs/Screenshot_2013-09-22-21-42-41.png"/>