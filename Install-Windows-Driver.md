### Download the driver file
- Download the driver from the link below.
  - https://github.com/ROBOTIS-GIT/OpenCM9.04/blob/master/arduino/opencm_arduino/tools/driver/opencm_driver.zip

### Connect OpenCM 9.04 to PC
- To install the USB driver, connect the PC and OpenCM9.04 via the USB cable as shown below.
- However, if you connect with multiple USB devices on the USB hub, avoid as much as possible and recommend a direct connection to the PC as possible. Sometimes the download fails if there is not enough current on the hub.
![](http://support.robotis.com/ko/images/product/opencm/os/opencm9.04_windows3.png)

### Install Driver 

- For Window 8 or 10, go to "PC settings -> Update and recovery -> Recovery -> Advanced startup -> Troubleshoot -> Advanced options -> Startup Settings -> Restart -> Select 7) Disable driver signature enforcement, and then restart" and then install using Run as administrator.
- In the previous step, connecting the OpenCM board to the PC will make a device called “ROBOTIS Virtual COM Port” appear in the Device Manager.

![](http://support.robotis.com/ko/images/product/opencm/os/opencm9.04_windows4.png)

- Right-click on that device and select “Update Driver Software”.
![](http://support.robotis.com/ko/images/product/opencm/os/opencm9.04_windows5.png)

- Next select “Browse my computer for driver software”.
![](http://support.robotis.com/ko/images/product/opencm/os/opencm9.04_windows6.png)

- Click on “Browse” and select the directory that you unzipped above(ROBOTIS\drivers).
![](http://support.robotis.com/ko/images/product/opencm/os/opencm9.04_windows7.png)

- Click Next and the installation proceeds.
If the USB driver is installed successfully, a message will appear that says “Windows has successfully updated your driver software” as shown below.
![](http://support.robotis.com/ko/images/product/opencm/os/opencm9.04_windows9.png)

- At this stage it is important to check in the Device Manager what COM Port number the ROBOTIS Virtual COM Port has just been installed as.
Connecting to another USB port may change the COM Port number so if you connected to another port then check again and proceed to download.
![](http://support.robotis.com/ko/images/product/opencm/os/opencm9.04_windows10.png)


