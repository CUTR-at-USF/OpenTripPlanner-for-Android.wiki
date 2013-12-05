#OpenTripPlanner for Android

<img src="https://github.com/CUTR-at-USF/OpenTripPlanner-for-Android/wiki/OTPAndroidRobot.png" width="124" height="148" align=right />

This project is an [open-source](http://www.apache.org/licenses/LICENSE-2.0.html) Android client for the [OpenTripPlanner project](http://www.opentripplanner.org).  It is designed to interface with any OpenTripPlanner server via the [OTP RESTful API](http://www.opentripplanner.org/apidoc/), implemented in the OTP [`opentripplanner-api-webapp` project](https://github.com/openplans/OpenTripPlanner/tree/master/opentripplanner-api-webapp).

A list of public OTP servers is kept in the [OTP Server Directory](https://docs.google.com/spreadsheet/ccc?key=0AgWy8ujaGosCdDhxTC04cUZNeHo0eGFBQTBpU2dxN0E&hl=en_US&authkey=CK-H__IP#gid=1) (a Google Docs spreadsheet), and all mobile clients will be able to plan trips automatically using whichever server is appropriate for their current location.

##Download the App!

Download the app via the [Google Play store](https://play.google.com/store/apps/details?id=edu.usf.cutr.opentripplanner.android).

[![Google Play logo](http://www.android.com/images/brand/android_app_on_play_logo_large.png)](https://play.google.com/store/apps/details?id=edu.usf.cutr.opentripplanner.android)

See the [Release Notes](https://github.com/CUTR-at-USF/OpenTripPlanner-for-Android/wiki/Release-Notes) for version details.

## Current Features
<img src="https://github.com/CUTR-at-USF/OpenTripPlanner-for-Android/wiki/DeviceArt1-cropped.png" width="338" height="525" align=right />
* Plan trips via bus, bike, and walk that are linked together (i.e., multi-modal trips)
* Draggable markers for start/end locations
* Sliding panel for trip options, including bike options (called "Bike triangle" on the OTP website), allowing custom bike trips to balance how quick, flat, and "bike-friendly" trip results are
* Options to change wheelchair accessibility, max walk distance, etc.
* Trip itinerary displayed both on the map with markers for transitioning modes, to show info for the next mode, place and time when tapped, as well as a list of step-by-step directions.
* Options for various map tile providers including OSM and Google.
* Options for various Point-of-Interest search, including geo-coding, providers
* Auto-detection of closest OTP server based on the [OTP Server Directory](https://docs.google.com/spreadsheet/ccc?key=0AgWy8ujaGosCdDhxTC04cUZNeHo0eGFBQTBpU2dxN0E&hl=en_US&authkey=CK-H__IP#gid=1) (Can also use a custom URL to any OTP server REST API) 
* Feedback email for Android client maintainer or to particular OTP server maintainer
* Date and time support to plan a trip to an specific departure/arrival time.
* Saves your battery! Low energy consumption by using the [Google Play Services fused location provider](https://developer.android.com/google/play-services/location.html) for location information.

###Future features
* Add elevation graph
* Real-time navigation support, including auto-rerouting
* Text-to-Speech directions
* Text localization
* Favorites management for most common departures/destinations.

See our ["Issues" page](https://github.com/CUTR-at-USF/OpenTripPlanner-for-Android/issues?page=1&state=open) for a full list of planned features, which are labeled with an "Enhancements" tag.

###Presentations
Check out a [presentation](https://docs.google.com/leaf?id=0B8oU647elPShNWI2NDA4NzEtMjNmZC00MTczLTg4YTAtZWExMzMwNmU0NTU3&hl=en_US&pli=1) about this app from the 2011 OpenTripPlanner Workshop in Portland, Oregon (starting on slide 33).

## Adding your region to OTP Android

In our current architecture, each region is responsible for maintaining their own OTP server.  So, you'd need to set up a new OTP server instance as specified at https://github.com/opentripplanner/OpenTripPlanner/wiki (like normal).

When you have an OTP server setup for your region, note that there is a "Custom Server URL" option in the OTP Android app Settings.  You can test to make sure everything works in the app by entering your server URL in this box (e.g., `http://opentripplanner.usf.edu/opentripplanner-api-webapp/ws`).

Please be sure to check out the ["Testing the app with your own OTP Server" page in the Developer Guide](https://github.com/CUTR-at-USF/OpenTripPlanner-for-Android/wiki/Developer-Guide#testing-the-app-with-your-own-otp-server) for more details.

After you've tested to make sure OTP Android works with your server, just contact the OTP Developers Group requesting to add your server to the app, and we'll make it available to all OTP Android users by adding it to the [OBA Server Directory](https://docs.google.com/spreadsheet/ccc?key=0AgWy8ujaGosCdDhxTC04cUZNeHo0eGFBQTBpU2dxN0E&usp=drive_web&authkey=CK-H__IP&authkey=CK-H__IP#gid=0)



## Developers
If you'd like to get your own version of the app working based on the source code, check out our [Developer Guide page](https://github.com/CUTR-at-USF/OpenTripPlanner-for-Android/wiki/Developer-Guide).

We'd love to work with other developers who might be interested in knocking off one or two of the above planned features.  Please let us know if you're interested in helping out by emailing Sean Barbeau at barbeau@cutr dot usf.edu.

OpenTripPlanner for Android source code  (i.e., this Github repo) is licensed under the [Apache 2.0 license](http://www.apache.org/licenses/LICENSE-2.0.html).  OTP Android uses classes from the main OTP project to aid in the deserialization of OTP REST API responses.  These classes are maintained in a [separate Github project](https://github.com/CUTR-at-USF/opentripplanner-pojos/wiki), are licensed under the [L-GPL license](http://www.gnu.org/licenses/lgpl-3.0.txt) per the [main OTP project](https://github.com/openplans/OpenTripPlanner/wiki).

Some development was done as part of the [Google Summer of Code 2013 OTP for Android project](https://github.com/CUTR-at-USF/OpenTripPlanner-for-Android/wiki/Google-Summer-of-Code-2013)!

**Mailing List** - [OpenTripPlanner Developer list](https://groups.google.com/forum/#!forum/opentripplanner-dev) - Just be sure to mention "OTP Android" in the subject line.

## Acknowledgements

Please see our [Acknowledgements page](https://github.com/CUTR-at-USF/OpenTripPlanner-for-Android/wiki/Acknowledgements)!