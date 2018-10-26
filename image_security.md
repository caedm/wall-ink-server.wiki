The wall ink devices display whatever image they receive from the wall-ink-server.  To protect the security of the images transferred from a wall-ink-server to a wall-ink device, and also to protect unauthorized images from a "man in the middle" attack from being displayed on a wall-ink device, all images to be displayed are encrypted in transit.

The ```key.h``` file on the wall-ink-server contains the encryption passphrase used to encrypt the images when they are sent to the client.  That same pass phrase is stored on the wall-ink device and is used to decrypt the image before being displayed on the e-ink screen.

The main motivation for implementing this encryption was to stop unauthorized images from being displayed on devices in public places.  Another use would be to protect private images transmitted on a network that are destined to be displayed on a wall-ink device in a private location.

