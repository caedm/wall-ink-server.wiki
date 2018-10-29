## What is a plugin?

Wall-ink devices can display any image that a wall-ink-server sends them.  Plugins are a way to organize delivering different kinds of images to wall-ink devices.  

Currently there are plugins for displaying a day's schedule for a room, and for displaying static images.  But other examples of plugins could be:
* A weather station
* Retail sales price labels
* A weekly or monthly calendar of events
* A building directory showing locations of events or personnel

A plugin could be anything, as long as it makes sense to display the resulting image on an e-ink screen that is only updated periodically.

<img src="https://i.imgur.com/W1smB71.png">

## What is a scheduler plugin?
The first plugins created for the wall-ink server were specifically designed for scheduling rooms.  Code was written to take a day's a schedule, in a simple text format, and create an up-to-date listing of what was happening in that room.  Additional "scheduler" plugins can be created fairly easily by leveraging the existing code that takes text input for the day's schedule and creates a new image for the wall-ink devices on the fly.

All that is required is to create a function that produces a daily schedule in text like this:

```
EB Team Room #224
Team 23 Meeting
2018-10-23 08:00:00
2018-10-23 10:00:00
Math Study Group
2018-10-23 11:00:00
2018-10-23 12:00:00
Physics Study Group
2018-10-23 12:00:00
2018-10-23 14:00:00
Farm Robot Group
2018-10-23 14:30:00
2018-10-23 16:00:00
Hybrid Rocket Project
2018-10-23 16:00:00
2018-10-23 18:00:00
```
That schedule will create up-to-date images throughout the day that look like this:

<img src= "https://i.imgur.com/NNI1ogo.png"  width="300">

Scheduler plugins could easily be written to include other scheduling engines such as:
* Microsoft Outlook
* iCal
etc...

## What is required to create a plugin?
Wall-ink-server plugins need code to perform two main purposes
1. Interface with the device manager website
1. Create images to be displayed on a wall-ink device


A wall-ink device simply displays whatever image it receives from the wall-ink-server.  It does however need to be sized correctly, and be in the format that the wall-ink device firmware can understand.  





A plugin will need to be written in PHP to interface with the device manager, and will need to generate an image to send to a wall-ink device.  If a plugin is used for scheduling, it can re-use the existing code that turns a text schedule into a compatible image to be displayed on a wall-ink device.  Otherwise, a plugin will need to create a compatible image to display on the device screen.