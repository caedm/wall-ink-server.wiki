## Settings for the device database
#### deviceDatabaseServer  
Hostname of where the device database is stored
#### deviceDatabaseUsername
Username used to access device database
#### deviceDatabasePassword
Password used to access device database

## Settings for the example_plugin
#### example_pluginCalendarDisplayUrl
Url displayed on the wall-ink displays so users know what website to go to to schedule resources.  
See reference photo below with url highlighted in red.

<img src="https://imgur.com/onP2RXc.jpg" width="300">

#### example_pluginQrCodeBaseUrlBeginning
#### example_pluginQrCodeBaseUrlEnd

## Settings for the google calendar plugin
#### googleCalendarDisplayUrl
#### googleCalendarQrCodeBaseUrlBeginning
#### googleCalendarQrCodeBaseUrlEnd

## Settings for the booked plugin
#### bookedDatabaseServer
Name or address of server that houses the booked database.  The wall-ink-server plugin for booked does not use the booked API, but reads directly from the database.
#### bookedDatabaseUsername
Username used for read-only access to the booked database
#### bookedDatabasePassword
Password for the above user.
#### bookedDisplayUrl
Similar to example_pluginCalendarDisplayUrl above, 
#### bookedQrCodeBaseUrlBeginning
#### bookedQrCodeBaseUrlEnd

## Settings for the wall-ink-server website
#### webDirectory
Directory that the wall-ink-server web presence will run out of.  When the project is compiled, the web site will be built in this directory.
#### rrdDirectory

