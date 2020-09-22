### Start Raspberry 
To start the RPi, press the [SW1 button of the PiJuice](https://github.com/PiSupply/PiJuice/tree/master/Hardware#hardware)
### Connect to Raspberry
To connect to the RPi, you have three options:
1. Configure a [WiFi hotspot](https://support.microsoft.com/en-us/help/4027762/windows-use-your-pc-as-a-mobile-hotspot) on your computer with the following informations  
    > Name: AutonomousRcCar  
    > Password: 123456789  
    > Fequency: 2.4GHz  

    The RPi will automatically connect to the WiFi in less than 30s.  
    <img src="https://www.downloadclipart.net/large/46564-message-attention-icon-clipart.png" alt="IMPORTANT" width=3%></img> The hotspot must be set before the RPi is start. If the RPi doesn't connect to the WiFi, restart it ([Stop it with SW1](https://github.com/maximecharriere/AutonomousRcCar/wiki/Connect-to-the-car#stop-the-raspberry) and start it again).  
    Once you have access to RPi, you can change the name of the WiFi. See [link](https://www.raspberrypi.org/documentation/configuration/wireless/wireless-cli.md) for informations. 
1. [Connect with a RJ45 cable](https://medium.com/@jrcharney/connect-your-raspberry-pi-to-your-computer-via-ethernet-4564e1e68922). The disadvantage is that the car will no longer be wireless.  
1.  Connect a HDMI screen, keyboard and mouse to the RPi.  
This option isn't wireless, but when the WiFi doesn't work, it's good to have an alternative solution.
### Stop the Raspberry
To stop the RPi, you can:
 - Tap `sudo halt` in the command prompt if you have access to it.
 - Press [SW1 button](https://github.com/PiSupply/PiJuice/tree/master/Hardware#hardware) for 5-10s to do a **soft stop**. LED2 will blink and RPi will halt in less than 60s.
 - Press SW1 button for more than 10s to do a **hard stop**. 5V GPIO will be turn off.

