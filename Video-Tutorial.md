Welcome to the tutorial on how to use the app. Here, you will find explanations of functionality and design, with video demonstrations. 

## Table of Contents
1. [Requirements](#requirements)
1. [On Startup](#on-startup)
1. [Selecting Origin and Destination](#selecting-origin-destination)
1. [Moving to Destination](#traveling-to-destination)
1. [Running on Device that doesn't support Bluetooth](#running-no-bluetooth)

<a name="requirements"/>

## Requirements 
You will need an **Android phone** (this app cannot run on iOS) that supports **Bluetooth** and **Location/GPS**. 

<a name="on-startup"/>

## On Startup

<img align="left" src="https://user-images.githubusercontent.com/46125838/82790832-13b0ad80-9eb0-11ea-8d73-113e3d9693bc.png"/>

This is the first screen of the app. Listed are **nearby devices** your phone is able to connect with **Bluetooth**, and the devices' Bluetooth addresses. 

When using the Naviglass project, you would wear the Naviglass virtual reality glasses and **select** the Naviglass **Raspberry Pi** from this list. Then, your phone would pair with the Pi. 

Side Note: app has a bug where if you change orientation of the phone, it restarts. Please lock the orientation to prevent app from restarting. 

<br clear="left"/><br />

<img align="left" src="https://user-images.githubusercontent.com/46125838/82761361-59805e00-9e3d-11ea-871a-9328c64b106c.gif"/>

If **Bluetooth** is turned **OFF**, the app asks for permission to turn it on. 

The app asks for permission to access phone **Location/GPS**. If Location is turned **OFF**, app sends a notification: "_Location is disabled. App requires location access_". 

If you **click on a device** from the **list** of Bluetooth devices, a **map** (powered by Google Maps) occupies full-screen. In the video, it's a world map at first, because app does not know your phone's whereabouts. After you manually turn on Location on Settings, your location is positioned on the center of the map. 

Side Note: In rare circumstances, location needs to be refreshed on phone. In this case, app sends notification: "Unable to retrieve last known location. Please move device". You should shake the phone or move a few steps. 

<br clear="left"/><br />

<a name="selecting-origin-destination"/>

## Selecting Origin and Destination 

<img align="left" src="https://user-images.githubusercontent.com/46125838/82761565-c7795500-9e3e-11ea-9e6b-d9d2d1b5400e.gif"/>

You can refresh the list of Bluetooth devices by **swiping down** on the list. If a nearby device was initially undetected and is not on the list, it would appear after the refresh. 

Your location is automatically labeled as the **Origin**. You can select and change your **Destination** by **clicking on a place** on the map, or by searching for a place on the **Google Maps toolbar**. The **route** is drawn on map in solid red line. 

After selecting final destination, you would click button **SET DESTINATION** on bottom left. This button signals the app to **send information** about destination and route **to Raspberry Pi** via Bluetooth. 

Side Note: The app only supports destinations reasonably close to the origin because of limitations of the Pi. If destination is too far away, app sends a notification: "Map image is too big for the phone. Please select a closer destination" 

<br clear="left"/><br />

<a name="traveling-to-destination"/>

## Moving to Destination

<img align="left" src="https://user-images.githubusercontent.com/46125838/82761754-15db2380-9e40-11ea-901f-534b98fb7c71.gif"/>

In this video, continued from previous video, the user starts from origin and drives towards destination. Location of the user is indicated on map by the blue dot. 

You can move the map around and change its zoom. However, at any time you move, the **map** automatically **adjusts to center your new location** and **returns to default zoom** level.

You can reference the map for directions. However, if you are wearing Naviglass glasses, the glasses would show you the route and the view around you. 

<br clear="left"/><br />

<a name="running-no-bluetooth"/>

## Running on Device that does not support Bluetooth

<img align="left" src="https://user-images.githubusercontent.com/46125838/82762059-27252f80-9e42-11ea-9fa9-f77df8e58554.png"/>

If the app is started on a device that does not have Bluetooth functionality, it will close itself and send a notification: "_Bluetooth is not available in this device. Terminating application_". This is because the app requires Bluetooth connection to communicate with the Pi. 

<br clear="left"/>