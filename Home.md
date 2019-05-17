# Welcome to the ECE-387 Group Project wiki!
## General Description:
The Goal of Group Project is creating a smart locker which consist with following functions:
* Identify Authority
* Remote Lock & Unlock
* Touch Screen Input Lock & Unlock
* Touch Screen Guide
* Security System

## Group Member:
* Weiguang Zhao
* Geng Zhang
* Hao Wang
* Xin He



The BarCode Scanner doesn't need any Library. Only User Manual was used as reference. The Scanner need one Serial port for data transmission. When the Scanner scan the QR code or Barcode, it would return a group of numbers going through the RXD output line to the Arduino. To store the Barcode without SD card, EEPROM library was used which allow the user to store the short message on the Arduino memory. EEPROM is like an array , but only can store one byte for each slot. When the QR Code was scanned and Arduino receive the data, the Arduino would take multiple slots to store those data.

The Android App was using the QR code generator library which had already preinstalled in the Android Studio. The Android provide a interface to log in and generate the QR code with the inputted user name. The user need get correct password to proceed the previous operation. Also, there is a button set for linking the web page. 
