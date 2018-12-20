The iCalWeb plugin was created to display the schedule of a room from an iCal file.  This plugin was created initially to enable web-published Exchange / Outlook calendars to be displayed on a wall-ink device, but will work with any ical file that the [icalparser](https://github.com/caedm/icalparser) library can interpret.  Thanks to [Roman Ožana](https://github.com/OzzyCzech) for the icalparser!  This parser has been tested successfully with the wall-ink-server project on a variety of ical files including Exchange / Outlook, web-published Google Calendars, and other random ical calendars from public sources.  Several functioning example calendars are included with the plugin.

## Does it support Exchange / Outlook?
The short answer is **yes!**  The iCalWeb plugin can display any iCal file that the icalparser can parse, including web-published Outlook calendars.  The iCalWeb plugin does not use the EWS API to talk to an Exchange server.  It simply reads and processes ics files from a URL.  This means it can do Outlook, and a whole lot more.

## Installation
1. Activate the iCalWeb plugin by setting ```icalWebPluginActive="true"``` in the [settings.cfg](https://github.com/caedm/wall-ink-server/wiki/Settings.cfg) file.  Set the other settings for the plugin as appropriate for your situation.

1. Edit the information in ```wall-ink-server/web/config/icalweb_calendars.php.example``` and save the file as ```wall-ink-server/web/config/icalweb_calendars.php```.  See notes below on how to use the icalweb_calendars.php file.

## icalweb_calendars.php config file
The settings file for the iCalWeb plugin is located at ```wall-ink-server/web/config/icalweb_calendars.php```.  It allows for multiple



