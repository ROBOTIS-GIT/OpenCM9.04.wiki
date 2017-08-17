## Contents

 - [Install the Arduino IDE](#install-the-arduino-ide)
 - [Run the Arduino IDE](#run-the-arduino-ide)
 - [Porting the OpenCM9.04 board to the Arduino IDE](#porting-the-opencm904-board-to-the-arduino-ide)
 - [Install the OpenCM9.04 package via Boards Manager](#install-the-opencm904-package-via-boards-manager)

***


## Install the Arduino IDE

Download the latest version of Arduino IDE from the official arduino homepage, and install it. Currently, the OpenCM9.04 will be on service in the version 1.6.4 or later.

[https://www.arduino.cc/en/Main/Software](https://www.arduino.cc/en/Main/Software)


## Run the Arduino IDE

To run the Arduino IDE on Mac platform, click the Arduino IDE icon as follows.

![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/arduino_mac_01.png?raw=true)

![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/arduino_mac_02.png?raw=true)




## Porting the OpenCM9.04 board to the Arduino IDE

### Preferences
After Arduino IDE is run, click File → Preferences in the top menu of the IDE. When the Preferences window appears, copy and paste following link to the Additional Boards Manager URLs textbox. (This step may take about 20 min.)

https://raw.githubusercontent.com/ROBOTIS-GIT/OpenCM9.04/master/arduino/opencm_release/package_opencm9.04_index.json

![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCM9.04/opencm9.04_linux_1.png?raw=true)


### Install the OpenCM9.04 package via Boards Manager
Click Tools → Board → Boards Manager.
![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCM9.04/opencm9.04_linux_2.png?raw=true)

Type OpenCM9.04 into the textbox to find the OpenCM9.04 by ROBOTIS package. After it finds out, click Install.
![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCM9.04/opencm9.04_linux_3.png?raw=true)

After the installation, “INSTALLED” will be appeared.
![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCM9.04/opencm9.04_linux_4.png?raw=true)

See if OpenCM9.04 Board is now on the list of Tools → Board. Click this to import the OpenCM9.04 Board source.
![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCM9.04/opencm9.04_linux_5.png?raw=true)

### Port setting
This step shows the port setting for the program uploads. The OpenCM9.04 should be connected to the PC and the OpenCM9.04 via the USB ports.

Select Tools → Port → /dev/ttyACM0.
```
The value of /dev/ttyACM0 may be different depending on the environment connected to the PC.
```

![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCM9.04/opencm9.04_linux_6.png?raw=true)














