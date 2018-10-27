Wall-ink-server plugins need code to perform two main purposes
1. Interface with the device manager website
1. Create images to be displayed on a wall-ink device


A wall-ink device simply displays whatever image it receives from the wall-ink-server.  It does however need to be sized correctly, and be in the format that the wall-ink firmware can understand.  





Your plugin will need to be written in PHP to interface with the device manager, and will need to generate an image to send to a wall-ink device.  If your plugin is used for scheduling, you can re-use the existing code that turns a text schedule into a compatible image to be displayed on a wall-ink device.  Otherwise, your plugin will need to create a compatible image to display on the device screen.