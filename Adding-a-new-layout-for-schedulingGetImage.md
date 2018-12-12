This page is not done.

At some point, it may be desirable to add a new layout for schedulingGetImage. This will need to happen mainly in ```cplusplussource/layouts.cpp```. The easiest way to add a layout is to copy a different layout (such as drawImage7), then modify it. An explanation of the functions used in these layouts follows:

### ```setSleepTime(uint32_t increment)```
This function sets the sleep time for the device based off of the increment submitted. Increment is a positive integer in seconds. It will try to make all of your Wall-Ink devices refresh at the same time. If you set your increment to 1800 (30 minutes), it will tell them to refresh 2 minutes before the next half-hour mark. For example, ```setSleepTime(1800);```

### ```canvas->setFont(const GFXfont *f)```
Use this to set the font used by ```drawFancyString```. For example, ```canvas->setFont(&FreeSansBold18pt7b);```

### ```canvas->setTextColor(uint16_t c)```
Sets the text color. Should work with 1 or 0. For example, ```canvas->setTextColor(1);```

### ```canvas->setTextWrap(bool w)```
Sets whether text drawn by ```drawFancyString``` will wrap around the edge of the screen. For example, ```canvas->setTextWrap(false);``

### ```drawFancyString(std::string str, int16_t x, int16_t y);```
Draws a string with the settings set by the above functions. For example, ```drawFancyString(currentTitle, 8, 140);```

### ```parseReservations(std::string* reservations)```
Takes in the ```reservations``` array and parses it into a more useable format. For example, ```std::vector<reservation> reservs = parseReservations(reservations);```

### ```drawRect(int x, int y, int width, int height, unsigned char color)```
Draws a rectangle of the specified size & color at the specified spot. For example, ```drawRect(xOffset, yOffset, 48, 23, 1);

### ```uint16_t getTextWidth(std::string str)```
Returns the width the text would be, were it to be drawn. For example, ```getTextWidth("foo");```

### ```int putQrCode```

### ```reservationBlockToTime```

### ```militaryTimeToNormalPersonTime```