This page contains instructions for configuring and building the OpenTripPlanner Android app from the source code.

## Getting Started

First, you'll need a JDK installed.  We recommend [JDK 1.6](http://www.oracle.com/technetwork/java/javase/downloads/index.html).

Next, we suggest you use [Eclipse](http://www.eclipse.org/downloads/) for an IDE (The "EE" version is suggested).  You'll also need the [Android SDK](http://developer.android.com/sdk/installing/index.html), and finally the [Eclipse Android plugins](http://developer.android.com/sdk/installing/installing-adt.html).  Follow the instructions at the above linked pages to set up Eclipse and the Android SDK and plugin.

## Getting the code

The OTP Android app code is versioned using Git, so you can use your favorite Git client or the [Eclipse Git Plugin "EGit"](http://www.eclipse.org/egit/download/) to clone the OTP Android repository from this URL:

`https://github.com/CUTR-at-USF/OpenTripPlanner-for-Android.git`

## Building the project

Use the normal Eclipse "Clean and build" process."  Yup, its that easy!

## Setting up your own Google Places API key

To use the [Google Places API](https://developers.google.com/places/documentation/), you need a developer key.  This key should be your own private key, so by default we don't include a key in the repository.

To add your own key, create a text file “res/raw/googleplaceskey.txt” in the Android project that contains only your developer key in plain text.  The app will [check for this key file](https://github.com/CUTR-at-USF/OpenTripPlanner-for-Android/blob/master/src/edu/usf/cutr/opentripplanner/android/tasks/OTPGeocoding.java#L150) when using the Google Places API, and if the key exists the app will use it.

## Troubleshooting

If you hit a compilation problem in Eclipse, we recommend cleaning your application, then shutting down Eclipse.  Restart Eclipse, and then build the project.  This solves most issues.