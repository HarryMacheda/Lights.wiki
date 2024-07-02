# Setting up the config
## Operating system
### Imager
To install the OS we use "Raspberry Pi OS" which images a microUSB Card.
The installer can be downloaded from [here](https://www.raspberrypi.com/software/)
### Write to drive
Using a microUSB reader plug the drive into your computer.
Running the Raspberry Pi Imager select the following:
1. Raspberry Pi Device: Raspberry Pi 3 (or your version of pi)
2. Operating system: Use recommended OS
3. Storage: Select your sd card
![](https://github.com/HarryMacheda/Lights/blob/main/Documentation/Images/Wiki/Set%20up/Installing%20Raspberry%20PI/Imager-Devices.png)

Then click next
You will then have the option to edit the seetings here you can configure the pi to run headless, and allow control from other computers  
## General Settings
In the general tab of settings we want to:
* Set hostname to allow us to discover the device easier.
* Set username and password to protect your device remeber for later
* Configure your wifi
    1. This should auto poulate with the credentials of the network you are currently connected with (if using wifi).
    2. Otherwise you should enter the details of the network the device should use.
    3. Set the country to your countries code.

![](https://github.com/HarryMacheda/Lights/blob/main/Documentation/Images/Wiki/Set%20up/Installing%20Raspberry%20PI/Imager-Settings-General.png)

## Services
Here we want to enable ssh and use password authentication.

![](https://github.com/HarryMacheda/Lights/blob/main/Documentation/Images/Wiki/Set%20up/Installing%20Raspberry%20PI/Imager-Settings-Services.png)

## Setting up SPI Device
Once you have imaged the sd card we now need to enable the spi device so we can communicate with the LEDS.
To do this open the devices boot drive (the one you just imaged this may require removing the devices and reinserting it)

* Open the config.txt file
* Uncomment the line "dtparam=spi=on"
* Add the two lines 
    1. core_freq=250
    2. core_freq_min=250
![](https://github.com/HarryMacheda/Lights/blob/main/Documentation/Images/Wiki/Set%20up/Installing%20Raspberry%20PI/Coot-Config-SPI.png)
