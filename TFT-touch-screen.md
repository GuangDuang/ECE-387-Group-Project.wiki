For this smart locker system, here use a 2.8 TFT touch screen as input to transmit information and achieve different pages transition. In order to use this Arduino Touchscreen easily, three libraries were used respectively are Adafruit TFTLCD library, Adafruit GFX library, and the Touchscreen library. The resolution of the touch screen is 320*240, so use this number can locate the position of all texts and boxes. Then the touchable range of the entire touch screen is determined by the coordinate system, from 0 to 480 on the x-axis, from 0 to 320 on the y-axis, and then each touchable area is determined by these coordinate points. Each time the user clicks on the screen, we convert the point coordinates into pixels using the map function, after conversion if that point in the area is we wanted then the touch screen will jump to the next page. 

This touchscreen will guide people how to use this locker through the feedback it gives to users. In the first page the user needs to verify their identity, only verification passed the screen will jump to the next page. On the next page, the user needs to set a 4-digital password to lock the door of this locker and use it. And, after the user sets the password in the keypad interface, the password will be transmitted to the Arduino Mega board and saved. After the door lock is locked, only the same password can be entered to open the locker. If the entered password is incorrect three times, the user needs to go back to the first page to re-verify the identity which greatly improves the security of the locker. 

Resources: https://www.youtube.com/watch?v=_h4LrQCqj1Y

Library: https://drive.google.com/file/d/1OuSdQFd0ItvXli4jPaJdNnARiqeYLVIH/view 

         https://educ8s.tv/arduino-touch-screen-tutorial/
