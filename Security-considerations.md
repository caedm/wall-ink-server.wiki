## Image security

The [wall ink devices](https://github.com/caedm/wall-ink) display whatever image they receive from the [wall-ink-server](https://github.com/caedm/wall-ink-server).  To protect the security of the images transferred from a wall-ink-server to a wall-ink device, and also to protect unauthorized images from a "man in the middle" attack from being displayed on a wall-ink device, all images to be displayed are prepended with a MAC (message authentication code).  Formatting of the necessary "wink" file is discussed in detail in the [image formats wiki article](https://github.com/caedm/wall-ink-server/wiki/Wall-ink-image-formats-and-image-handling).

The imageKey setting in [settings.cfg](https://github.com/caedm/wall-ink-server/wiki/Settings.cfg) contains the key used to generate the MAC. That same key is stored on the wall-ink device and is used to verify the image before it is displayed on the e-ink screen.

The main motivation for implementing this system was to stop unauthorized images from being displayed on devices in public places.

## htaccess files
Properly configured htaccess files are the only thing stopping others from accessing your device manager website,  your settings.cfg file, and all other files on your wall-ink-server website.  If you want to keep these files and web pages to yourself, make sure that your htaccess files are configured properly for your environment.  It is highly recommended that you test the security of especially your settings files to make sure your database passwords are not world readable.  There also may be apikeys or other passwords involved in your plugins which would also need to be protected by htaccess files.  The defaults may work in some environments, but should be verified in your environment.

## Input sanitation
Files on the server that take input and are publicly available (such as get_image.php) have their inputs sanitized. This should protect against SQL injection attacks. Buffer overflows shouldn't be possible against PHP programs, but if they were, this sanitation should protect against those too.