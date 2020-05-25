Welcome to the tutorial on how to use the app. Here, you will find explanations of functionality and design, with video demonstrations. 

## Table of Contents
1. [Requirements](#requirements)
1. [On Startup](#on-startup)
1. [Selecting Origin and Destination](#selecting-origin-destination)
1. [Traveling towards Destination](#traveling-to-destination)
1. [Running on Device that doesn't support Bluetooth](#running-no-bluetooth)

<a name="requirements"/>

## Requirements 
You will need an Android phone (this app cannot run on iOS) that supports Bluetooth and Location/GPS. 

<a name="on-startup"/>

## On Startup

<img align="left" src="https://user-images.githubusercontent.com/46125838/82790832-13b0ad80-9eb0-11ea-8d73-113e3d9693bc.png"/>

This is the first screen of the app. Listed are nearby devices your phone is able to connect with Bluetooth, and the devices' Bluetooth addresses. 

When using the Naviglass project, you would wear the Naviglass virtual reality glasses and select the Naviglass Raspberry Pi from this list. Then, your phone would pair with the Pi. 

Side Note: app has a bug where if you change orientation of the phone, it restarts. Please lock the orientation to prevent restarting. 

<br clear="left"/><br />

<img align="left" src="https://user-images.githubusercontent.com/46125838/82761361-59805e00-9e3d-11ea-871a-9328c64b106c.gif"/>

If **Bluetooth** is turned **OFF**, the app asks for permission to turn it on. 

The app asks for permission for **Location/GPS**. If Location is turned **OFF**, app sends a notification: "Location is disabled. App requires location access". 

If you click on a device from the startup list, a **map** (powered by Google Maps) occupies full-screen. In the video, it's a world map at first, because app does not know your phone's whereabouts. After you manually turn on Location on Settings, your location is positioned on the center of the map. 

Side Note: In rare circumstances, location needs to be refreshed on phone. In this case, app sends notification: "Unable to retrieve last known location. Please move device". You should shake the phone or move a few steps. 

<br clear="left"/><br />

<a name="selecting-origin-destination"/>

## Selecting Origin and Destination 

<img align="left" src="https://user-images.githubusercontent.com/46125838/82761565-c7795500-9e3e-11ea-9e6b-d9d2d1b5400e.gif"/>

You can refresh the startup list by swiping down (e.g. if a nearby device was initially undetected and doesn't appear on the list). The map appears only after you select a device on the list, because app requires Bluetooth connection with Raspberry Pi. 

Your location is automatically labeled as **Origin** on map. You can select and change your **Destination** by clicking a place on the map, or by searching for a place on the toolbar. The route is drawn on map in solid red line. 

After selecting the final destination, click button **SET DESTINATION** on bottom left. This button signals the app to send destination information to Raspberry Pi. 

Side Note: The app only supports destinations reasonably close to the origin because of limitations of the Raspberry Pi. If destination is too far away, app sends a notification: "Map image is too big for the phone. Please select a closer destination" 

<br clear="left"/><br />

<a name="traveling-to-destination"/>

## Traveling towards Destination

<img align="left" src="https://user-images.githubusercontent.com/46125838/82761754-15db2380-9e40-11ea-901f-534b98fb7c71.gif"/>

This video has been fast forwarded to appear that user is moving faster. 

At any time you move, the map automatically adjusts to center your new location and return to default zoom level. You can move the map around and change zoom level; however, the map will reset once the app detects a change in your location. 

You can reference the map for directions. However, if you are wearing the Naviglass glasses, the glasses would show the route and the view around you. 

<br clear="left"/><br />

<a name="running-no-bluetooth"/>

## Running on Device that does not support Bluetooth

<img align="left" src="https://user-images.githubusercontent.com/46125838/82762059-27252f80-9e42-11ea-9fa9-f77df8e58554.png"/>

If app is started on a device that does not have Bluetooth, it will close itself and send a notification: "Bluetooth is not available in this device. Terminating application". This is because it requires Bluetooth connection with the Pi. 

<br clear="left"/>