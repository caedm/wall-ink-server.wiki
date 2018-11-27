### Wall-ink-server debug mode

If you are experiencing problems with the device manager website, or downloading an image onto a wall-ink device, it is highly recommended to turn on the wall-ink-server "debug mode" in [settings.cfg](https://github.com/caedm/wall-ink-server/wiki/settings.cfg).  This enables php to send error messages to a web browser.  It is not necessarily a good idea to leave debug mode on permanently, because it can be used by hackers to help penetrate your system.

### Cannot load wall-ink-server website, the page is just blank.

This can be caused by a number of problems.  The device database might not be accessible, or perhaps a plugin is not working correctly.  To find out what the problem is, either check your web server's error logs, or turn on debug mode in [settings.cfg](https://github.com/caedm/wall-ink-server/wiki/settings.cfg), or both.

### Wall-ink website returns  "Uncaught Error: Call to a member function data_seek() on boolean"
This most likely means that your database has no table it it.  Make sure you have created the appropriate device database table in the installation instructions.