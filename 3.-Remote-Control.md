# How it Works
### After we identify our ID, we can use app to jump to website to do remote control(For identify ID See [Barcode](https://github.com/GuangDuang/ECE-387-Group-Project/wiki/Barcode--Scanner) Page). 

### If this locker is empty and you have identified our ID, this page with empty statement will display and wait for submitting Pin to lock this locker: 
![Empty](https://github.com/GuangDuang/ECE-387-Group-Project/blob/master/%E5%BE%AE%E4%BF%A1%E5%9B%BE%E7%89%87_20190518011203.jpg)
###  You need to enter an four digital Pin (Number 0-9) to lock this lock. If you enter a Pin longer our shorter than 4 digital or input a invalid value the Error page will display:
![Error](https://github.com/GuangDuang/ECE-387-Group-Project/blob/master/%E5%BE%AE%E4%BF%A1%E5%9B%BE%E7%89%87_20190518011214.jpg)
### Click the text on website to go back to "Empty" page to enter a valid Pin. After you submit a valid Pin. It will jump to a website show you successfully lock this locker:
![lockedGoBack](https://github.com/GuangDuang/ECE-387-Group-Project/blob/master/%E5%BE%AE%E4%BF%A1%E5%9B%BE%E7%89%87_20190518011225.jpg)
###  After click the text on website, this page with Locked statement will display and wait for submitting Pin to unlock this locker:  
![unlock](https://github.com/GuangDuang/ECE-387-Group-Project/blob/master/%E5%BE%AE%E4%BF%A1%E5%9B%BE%E7%89%87_20190518011211.jpg)
###  You need to enter an four digital Pin You set up before in website or [Touch Screen](https://github.com/GuangDuang/ECE-387-Group-Project/wiki/TFT-touch-screen).You also can use the same Pin you setup in website and unlock by using [Touch Screen](https://github.com/GuangDuang/ECE-387-Group-Project/wiki/TFT-touch-screen). After you enter a correct Pin it will display following page show you successfully unlock this locker or [Error Page.](https://github.com/GuangDuang/ECE-387-Group-Project/wiki/Remote-Control/_edit#you-need-to-enter-an-four-digital-pin-number-0-9-to-lock-this-lock-if-you-enter-a-pin-longer-our-shorter-than-4-digital-or-input-a-invalid-value-the-error-page-will-display)
# How to Setup
The remote control system is base on NodeMcu which is WiFi Module with ESP8266 Structure. You can find a lot libraries and tutorial video on internet. What I use to set  