## Image security

The [wall ink devices](https://github.com/caedm/wall-ink) display whatever image they receive from the [wall-ink-server](https://github.com/caedm/wall-ink-server).  To protect the security of the images transferred from a wall-ink-server to a wall-ink device, and also to protect unauthorized images from a "man in the middle" attack from being displayed on a wall-ink device, all images to be displayed are prepended with a MAC (message authentication code).  Formatting of the necessary "wink" file is discussed in detail in the [image formats wiki article](https://github.com/caedm/wall-ink-server/wiki/Wall-ink-image-formats-and-image-handling).

The imageKey setting in [settings.cfg](https://github.com/caedm/wall-ink-server/wiki/Settings.cfg) contains the key used to generate the MAC. That same key is stored on the wall-ink device and is used to verify the image before it is displayed on the e-ink screen.

The main motivation for implementing this system was to stop unauthorized images from being displayed on devices in public places.