## Main Idea
Security is a big concern when personal item getting stored at a public space. Therefore, I designed a security system to solve this problem. The system will be activated when the locker is forced open and the photo-resistor will work as a trigger. When the system is activated,the alarm will sound and the camera module will continually take pictures then store them in a SD card. Therefore,even if the thief destroys the camera, all the data will still be saved and available for later access.

## Library Used:
<SoftwareSerial.h>
<SD.h>

## Resources/Reference:
https://www.spinelelectronics.com/0.3mp_serial_camera/SC03MPD
https://www.arduino.cc/en/Reference/SD
https://www.arduino.cc/en/Reference/SoftwareSerial

## Notes
Through Arduino, the picture saving process takes a long time. It takes about 10 to 20 seconds for a image to be stored. A better processor could improve the situation. 


