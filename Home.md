Welcome to this wiki, the main source of documentation for **Naviglass Android application**. 

## Wiki Table of Contents
* [Home](/yeongeunkwon/Android-App-Naviglass/wiki) | Why it was made and how it works 
* [Video Tutorial](/yeongeunkwon/Android-App-Naviglass/wiki/Video-Tutorial) | Video demonstrations of functionality

## Purpose of the App
The Raspberry Pi was attached to the eye-glasses and programmed to display virtual reality on the user's view wearing the glasses. The Pi did not have access internet or GPS that were required to gather the data it needed (e.g. user location, destination, route). A phone was able to satisfy this gap with its 4G Network and GPS. The app retrieved data about the location of the phone, and information about to the route. The app converted those data into bytes and sent them to the Pi via Bluetooth. (separated) 

In addition, the app provided user interface and user-friendliness the Pi and the glasses could not. It provided a platform to search for and select a destination, and a map that indicated the current location and route that the user might find helpful while using the glasses. The Map was brought on to be displayed within the app with Google Maps SDK for Android. 

Once user selects the destination, the app retrieves information that included directions, various coordinates, and images of map containing the route, from Google Maps API. It draws the route on its map in red line, and sends the information in bytes to the Pi, so that the glasses can display the view around the user when travelling. 

It was assumed that the user is facing the same direction as the phone. The app sends the Pi the azimuth of the phone periodically. To send each data to the Pi separately so the Pi would be aware of which data it was receiving, the app splits data in chunks of 900 bytes, and send the chunks to the Pi one at a time. 
Some features added to the app in consideration for user-friendliness were refreshing the list of nearby Bluetooth devices when the list is swiped down in case of if the Pi is not discovered on the first time, being able to select the destination in more than one way, and periodically checking if GPS location and Bluetooth is still enabled on phone and their permissions allowed.
In writing the code, various sites on the web were referenced, including Google Maps Platform Documentation. 
