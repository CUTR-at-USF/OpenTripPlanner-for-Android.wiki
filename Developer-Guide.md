This page contains instructions for configuring and building the OpenTripPlanner Android app from the source code.

## Components

Before diving into the source, its helpful to understand the different pieces that help the OTP Android app to function.  Here's a list of some components that are used in the functionality of the OTP for Android app:

* [OSM Droid](http://code.google.com/p/osmdroid/) - Used for the map tiles and map overlays.
* [OTP POJOs project](https://github.com/CUTR-at-USF/opentripplanner-pojos-unversioned/wiki) - Defines the objects that are used in the deserialization of REST API responses from the OTP server.  We use [Jackson JSON Processor](http://wiki.fasterxml.com/JacksonHome) to deserialize JSON responses from the server.
* [OTP Server Directory (a Google Docs spreadsheet)](https://docs.google.com/spreadsheet/ccc?key=0AgWy8ujaGosCdDhxTC04cUZNeHo0eGFBQTBpU2dxN0E&hl=en_US&authkey=CK-H__IP#gid=1) - maintains the centralized list of OTP Server deployments and their coverage areas, so the app knows which OTP server it should communicate with to plan trips based on the user's location.
* [Google Places API](https://developers.google.com/places/documentation/) - Used for point-of-interest search.  Provides rich results based on Google's database for areas such as the U.S. Requires a developer key (see Customization section below).
* [Nominatim](http://wiki.openstreetmap.org/wiki/Nominatim) - Also used for point-of-interest search.  Provides results for points-of-interest that are recorded in [OpenStreetMap](http://www.openstreetmap.org/), which may provide more information than Google Places API for international locations (depending on the quality of Google Maps in the area).

## Getting Started

First, you'll need a JDK installed.  We recommend [JDK 1.6](http://www.oracle.com/technetwork/java/javase/downloads/index.html).

Next, we suggest you use [Eclipse](http://www.eclipse.org/downloads/) for an IDE (The "EE" version is suggested).  You'll also need the [Android SDK](http://developer.android.com/sdk/installing/index.html), and finally the [Eclipse Android plugins](http://developer.android.com/sdk/installing/installing-adt.html).  Follow the instructions at the above linked pages to set up Eclipse and the Android SDK and plugin.

### Getting the code

The OTP Android app code is versioned using Git, so you can use your favorite Git client or the [Eclipse Git Plugin "EGit"](http://www.eclipse.org/egit/download/) to clone the OTP Android repository

Here's our Github repo:

`https://github.com/CUTR-at-USF/OpenTripPlanner-for-Android.git`

If you plan on submitting improvements, we suggest you fork our project (instead of cloning our repo directly) and work off of your forked repo so you can commit to your own OTP Android repository and use Github's Pull Request feature to submit improvements for our review.

### Building and running the project

You'll need your own [Google Places API](https://developers.google.com/places/documentation/) key to point-of-interest search.  Follow the "Setting up your own Google Places API key" directions in the next section to set up your key.

JAR files for the libraries are included in the `libs` folder of the OTP for Android project, so you shouldn't need to do anything manually to include any dependencies.

After you've set up your Google Places API key, use the normal Eclipse "Clean and build" process.  Then, run the Android project on your device or an Android emulator.  Yup, its that easy!

## Customization

#### Setting up your own Google Places API key

To use the [Google Places API](https://developers.google.com/places/documentation/), you need a developer key.  This key should be your own private key, so by default we don't include a key in the repository.

To add your own key, create a text file “res/raw/googleplaceskey.txt” in the Android project that contains only your developer key in plain text.  The app will [check for this key file](https://github.com/CUTR-at-USF/OpenTripPlanner-for-Android/blob/master/src/edu/usf/cutr/opentripplanner/android/tasks/OTPGeocoding.java#L150) when using the Google Places API, and if the key exists the app will use it.

#### Updating the mobile REST API interface

We separate the Plain Old Java Objects (POJOs) used in the deserialization of the REST API responses into a different project.  Check out the [opentripplanner-pojos-unversioned project](https://github.com/CUTR-at-USF/opentripplanner-pojos-unversioned/wiki) for more information about the mobile REST API code.

## Troubleshooting

If you hit a compilation problem in Eclipse, we recommend cleaning your application, then shutting down Eclipse.  Restart Eclipse, and then build the project.  This solves most issues.

If you want to quickly test OTP server request/responses from an Android client, you might want to check out our ["OTP Java Client Test" project](https://github.com/CUTR-at-USF/OTP-Java-Client/wiki).  We developed this to help save development time during the iterative API testing process, as on start-up it automatically send a request to a hard-coded REST URL and immediately gives a response if it was successful.  This saves time over doing the same testing process manually in the main OTP for Android app.