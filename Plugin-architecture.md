## What is a plugin?

Wall-ink devices can display any image that a wall-ink-server sends them.  Plugins are a way to organize delivering different kinds of images to wall-ink devices.  

Currently there are plugins for displaying a day's schedule for a room, and for displaying static images.  But other examples of plugins could be:
* A weather station
* Retail sales price labels
* A weekly or monthly calendar of events
* A building directory showing locations of events or personnel

Alternatively, a plugin could simply be adding functionality for an additional scheduling platform such as:
* Microsoft Outlook
* iCal
etc...

A plugin could be anything, as long as it makes sense to display the resulting image on an e-ink screen that is only updated periodically.

<img src="https://i.imgur.com/W1smB71.png">

Wall-ink-server plugins need code to perform two main purposes
1. Interface with the device manager website
1. Create images to be displayed on a wall-ink device


A wall-ink device simply displays whatever image it receives from the wall-ink-server.  It does however need to be sized correctly, and be in the format that the wall-ink device firmware can understand.  





A plugin will need to be written in PHP to interface with the device manager, and will need to generate an image to send to a wall-ink device.  If a plugin is used for scheduling, it can re-use the existing code that turns a text schedule into a compatible image to be displayed on a wall-ink device.  Otherwise, a plugin will need to create a compatible image to display on the device screen.