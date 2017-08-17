## Contents

 - [USB port settings](#usb-port-settings)
 - [Compiler Settings](#compiler-settings)
 - [Install the Arduino IDE](#install-the-arduino-ide)
 - [Run the Arduino IDE](#run-the-arduino-ide)
 - [Porting the OpenCM9.04 board to the Arduino IDE](#porting-the-opencm904-board-to-the-arduino-ide)
 - [Install the OpenCM9.04 package via Boards Manager](#install-the-opencm904-package-via-boards-manager)

***




## USB port settings
Make the OpenCM9.04 USB port be able to upload the Arduino IDE program without root permission.
```
wget https://raw.githubusercontent.com/ROBOTIS-GIT/OpenCM9.04/master/99-opencm-cdc.rules
sudo cp ./99-opencm-cdc.rules /etc/udev/rules.d/
sudo udevadm control --reload-rules
sudo udevadm trigger
```


## Compiler Settings
Since the OpenCM9.04 libraries is built for 32 bit platform, 64 bit PC needs the 32 bit compiler relevants for the ArduinoIDE.
```
sudo apt-get install libncurses5-dev:i386
```


## Install the Arduino IDE

Download the latest version of Arduino IDE from the official arduino homepage, and install it. Currently, the OpenCR will be on service in the version 1.6.4 or later.

[https://www.arduino.cc/en/Main/Software](https://www.arduino.cc/en/Main/Software)

Then, extract the downloaded file to the desired folder and execute the installation file from the terminal. In this case, the example shown below makes the folder tools in the user’s top folder (~/). This folder will act as the Arduino IDE folder.
```
cd ~/tools/arduino-1.8.3
./install.sh
```

Set the file path of installed Arduino IDE as an absolute path named PATH in the bashrc file. Here recommends to use gedit editor. (Use another editor, if necessary.) Finally, source it to apply the changes.
```
gedit ~/.bashrc
export PATH=$PATH:$HOME/tools/arduino-1.8.3
source ~/.bashrc
```

## Run the Arduino IDE

To run the Arduino IDE on Linux platform, type into the terminal as follows.
```
arduino
```
![](http://turtlebot3.readthedocs.io/en/latest/_images/ide0.png)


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















