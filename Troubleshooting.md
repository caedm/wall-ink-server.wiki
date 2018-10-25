### Cannot load wall-ink-server website, the page is just blank.

This can be caused by a number of problems.  The device database might not be accessible, or perhaps a plugin is not working correctly.  To find out what the problem is, either check your web server's error logs, or turn on debug mode in settings.cfg, or both.

### Wall-ink website returns  "Uncaught Error: Call to a member function data_seek() on boolean"
This most likely means that your database has no table it it.  Make sure you have created the appropriate device database table in the installation instructions.