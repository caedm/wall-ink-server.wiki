
# Example voltage monitoring console.
This is an example voltage monitoring console.  Each row of images represents one wall-ink device.  The left image is the battery voltages reported in the last week.  The middle image is the battery voltages summarized for the last month, and the right image is the battery voltage summarized for the last year.


<img src="https://i.imgur.com/WGQMx0o.png" width="700">

# Voltages are relative!
Note that the [ESP8266 does not do a great job of reporting back an exact voltage](https://github.com/caedm/wall-ink/wiki/circuit#voltage-monitoring).  When placing brand new batteries in several dozen wall-ink devices, you will notice that every device reports back a different maximum voltage.  The most important thing we are looking for here, is a rapid decline in voltage to show that a battery is dying.  The voltage should be held constant for a very long time, and then should degrade rapidly over the course of a few weeks.

<img src="https://i.imgur.com/dNGUbnK.png" width="700">

To interperet the above graph, notice that reporting wasn't working until about June, where the voltage was constant through June and July around 3.1 volts.  June is when the voltage monitoring was turned on. Then sometime in late July to early August, the voltage dropped slightly.  This is the first warning sign that the batteries will be going out some time in the next few months or so.  Then there was a period of 1-2 months when voltages were not being reported properly to the system.  If you look at the other devices graphs, you will note that this was a system-wide problem. This means that the cron or service that queries the device database to save historical battery voltages was not running. When reporting resumed, the voltage is now being reported around 2.6v, and continues to drop.  This falling curve means that the device will have a dead battery soon and the batteries should be replaced.
