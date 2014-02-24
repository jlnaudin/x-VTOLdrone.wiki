**Test of the 2 axis Gimbal IMU board v1.1 from RCtimer with the BruGi 049 firmware**

Material
* RCtimer 2 axis Gimbal IMU board v1.1 (http://www.rctimer.com/product_884.html)
* 2 axis Gimbal mechanics from HobbyGaga 
* BruGi release 049 Open Source firmware (https://github.com/jlnaudin/x-VTOLdrone/tree/master/Gimbal/_BruGi)

Here a low cost Gimball brushless motor: (http://www.rctimer.com/product_1075.html)

**The main controller and Power board**
![alt text](https://raw.github.com/jlnaudin/x-VTOLdrone/master/Gimbal/images/BruGiGimbal_JLN1.jpg "The RCtimer 2 axis Gimbal IMU board")
![alt text](https://raw.github.com/jlnaudin/x-VTOLdrone/master/Gimbal/images/BruGiGimbal_JLN2.jpg "The RCtimer 2 axis Gimbal IMU board")
**The MPU6050 IMU board is placed below the GoPro mount as shown in the photo**
![alt text](https://raw.github.com/jlnaudin/x-VTOLdrone/master/Gimbal/images/BruGiGimbal_JLN3.jpg "The IMU board")
**To control the pitch with the DJI Phantom transmitter, an additional 4.7 KOhms potentiometer has been added on the original transmitter**
![alt text](https://raw.github.com/jlnaudin/x-VTOLdrone/master/Gimbal/images/BruGiGimbal_JLN7.jpg "The pitch control installation on the DJI Phantom transmitter")
![alt text](https://raw.github.com/jlnaudin/x-VTOLdrone/master/Gimbal/images/BruGiGimbal_JLN8.jpg "The pitch control installation on the DJI Phantom transmitter")
![alt text](https://raw.github.com/jlnaudin/x-VTOLdrone/master/Gimbal/images/BruGiGimbal_JLN10.jpg "The pitch control installation on the DJI Phantom transmitter")

**Then the DJI NAZAM assistant has been used to setup the gimball command for the pitch**
![alt text](https://raw.github.com/jlnaudin/x-VTOLdrone/master/Gimbal/images/Phantom_JLN1.jpg "The pitch control installation on the DJI Phantom transmitter")
![alt text](https://raw.github.com/jlnaudin/x-VTOLdrone/master/Gimbal/images/Phantom_JLN2.jpg "The pitch control installation on the DJI Phantom transmitter")

**Then installed on the DJI Phantom**
![alt text](https://raw.github.com/jlnaudin/x-VTOLdrone/master/Gimbal/images/BruGiGimbal_JLN4.jpg "The gimbal installation on the DJI Phantom")
![alt text](https://raw.github.com/jlnaudin/x-VTOLdrone/master/Gimbal/images/BruGiGimbal_JLN5.jpg "The gimbal installation on the DJI Phantom")
![alt text](https://raw.github.com/jlnaudin/x-VTOLdrone/master/Gimbal/images/BruGiGimbal_JLN6.jpg "The gimbal installation on the DJI Phantom")
![alt text](https://raw.github.com/jlnaudin/x-VTOLdrone/master/Gimbal/images/BruGiGimbal_JLN9.jpg "The gimbal installation on the DJI Phantom")
***
**The compilation setup for the BruGi firmware, don't forget to select the COM port and the good board**

**I strongly recommend to do an EEPROM CLEAR before uploading the firmware**
* BruGi release 049 Open Source firmware (https://github.com/jlnaudin/x-VTOLdrone/tree/master/Gimbal/_BruGi)

![alt text](https://raw.github.com/jlnaudin/x-VTOLdrone/master/Gimbal/images/BruGiGimbal_JLNset4.jpg "The Arduino setup for the Gimbal controller")

**PID setup used for the Gimbal**

![alt text](https://raw.github.com/jlnaudin/x-VTOLdrone/master/Gimbal/images/BruGiGimbal_JLNset1.jpg "The PID setup of the Gimbal")
![alt text](https://raw.github.com/jlnaudin/x-VTOLdrone/master/Gimbal/images/BruGiGimbal_JLNset2.jpg "The PID setup of the Gimbal")
![alt text](https://raw.github.com/jlnaudin/x-VTOLdrone/master/Gimbal/images/BruGiGimbal_JLNset3.jpg "The PID setup of the Gimbal")

* The parameters file used:*
https://github.com/jlnaudin/x-VTOLdrone/blob/master/Gimbal/params/blg-gimbal_Phantom_GoPro3.txt

***
* The Gimbal controller diagram v1.1*
![alt text](https://raw.github.com/jlnaudin/x-VTOLdrone/master/Gimbal/images/Controller.jpg "The Gimbal controller diagram v1.1")
![alt text](https://raw.github.com/jlnaudin/x-VTOLdrone/master/Gimbal/images/PowerDriver.jpg "The Gimbal power driver diagram v1.1")

link to the MPU 6050 datasheet: http://invensense.com/mems/gyro/documents/PS-MPU-6000A-00v3.4.pdf

***
**Test flight with a GoPro 3 on a DJI Phantom**
![alt text](https://raw.github.com/jlnaudin/x-VTOLdrone/master/images/BruGitest4.jpg "Test flight with a GoPro 3 on a DJI Phantom")
![alt text](https://raw.github.com/jlnaudin/x-VTOLdrone/master/images/BruGitest5.jpg "Test flight with a GoPro 3 on a DJI Phantom")
![alt text](https://raw.github.com/jlnaudin/x-VTOLdrone/master/images/BruGitest1.jpg "Test flight with a GoPro 3 on a DJI Phantom")
![alt text](https://raw.github.com/jlnaudin/x-VTOLdrone/master/images/BruGitest2.jpg "Test flight with a GoPro 3 on a DJI Phantom")
![alt text](https://raw.github.com/jlnaudin/x-VTOLdrone/master/images/BruGigimbaltest2.jpg "Test flight with a GoPro 3 on a DJI Phantom")
![alt text](https://raw.github.com/jlnaudin/x-VTOLdrone/master/images/BruGitest3.jpg "Test flight with a GoPro 3 on a DJI Phantom")

***
**The VIDEO of gimbal test flight with the BruGi 049 firmware**: 
[![alt text](https://raw.github.com/jlnaudin/x-VTOLdrone/master/images/BruGigimbaltest.jpg)](http://player.vimeo.com/video/87352432)

***
[Back to the x-VTOLdrone Tutorial menu](https://github.com/jlnaudin/x-VTOLdrone/wiki)