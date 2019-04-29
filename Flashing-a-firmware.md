The following documentation describes how to flash a new firmware on the DVID board.

## Arduino IDE and libraries

### IDE

First things first, we will need the [Arduino IDE](https://www.arduino.cc/en/Main/Software) installed.
On linux, you should also run the script `arduino-linux-setup.sh` which will add your user to the groups 
dialout, tty, uucp and plugdev and add some udev rules for your arduino.

When this is done we will need to select the proper programmer in 
`Tools > Programmer`. Since we use a USBAsp to program the Atmega328p, we
select **USBAsp**.

### Libraries

Now we will need to install the Adafruit libraries.
To do so, we navigate in **Tools > Manage libraries**.
Then we search for **adafruit SSD1306** and install Adafruit SSD1306.
We then search for **adafruit GFX** and install Adafruit GFX Library.

## USBasp and linux

If you use the USBasp on linux you will most probably encouter errors like this 
when trying to flash the card : 

~~~
avrdude: Warning: cannot open USB device: Permission denied
avrdude: error: could not find USB device with vid=0x16c0 pid=0x5dc vendor='www.fischl.de' product='USBasp'
~~~

This is simply because the default device permissions only allow root to write to it.

~~~
$ lsusb
Bus 003 Device 003: ID 16c0:05dc Van Ooijen Technische Informatica shared ID for use with libusb

[...]

$ ls -al /dev/bus/usb/003/003 
crw-rw-r-- 1 root root 189, 258 avril 11 22:33 /dev/bus/usb/003/003
~~~

To fix this issue we add a udev rule for the device.
There is a default udev rule packaged in the [USBasp firmware](https://www.fischl.de/usbasp/usbasp.2011-05-28.tar.gz) as well as a script to install it; 
however it will not work with Ubuntu 18.04.

On Ubuntu 18.04, the proper rule is :

~~~
SUBSYSTEMS=="usb", ENV{DEVTYPE}=="usb_device", ATTRS{idVendor}=="16c0", ATTRS{idProduct}=="05dc", MODE="0666"
~~~

You can put it in `/etc/udev/rules.d/99-USBasp.rules`.
To activate the new rule you should restart the `udev` service with :
~~~
sudo service udev restart
~~~

You can check that everything worked properly with :
~~~
sudo service udev status
~~~

You might have to restart the whole PC for the new rule to work.

## Flashing with Arduino IDE

When you have written your firmware code, or you have retrieved one from the DVID project,
the next step is flashing the firmware on the Damn Vulnerable IoT Device.
To flash the board with the Arduino IDE :

1. Select the programmer **USBasp** in **Tools > Programmer**.
2. Select the board **Arduino/Genuino Uno** in **Tools > Board**.
3. Verify and compile your sketch with **Sketch > Verify/compile**.
4. Upload your sketch to the board with **Upload using programmer**.


You can safely ignore the following warnings :
~~~
avrdude: warning: cannot set sck period. please check for usbasp firmware update.
avrdude: warning: cannot set sck period. please check for usbasp firmware update.
~~~