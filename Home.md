Welcome to the Hydroponics-Monitor wiki!

The goal of this project is to allow for remote monitoring of a hydroponics system using a raspberry pi 2 and a variety of sensors. The pi will collect sensor information that will be sent to Firebase for storage.

Values we will collect:
* pH
* Temperature
* Water level (float switch)
* Conductivity

## Raspberry Pi 2 Setup
If using a brand new device, refer to the official raspberry pi website for setup instructions: https://projects.raspberrypi.org/en/projects/raspberry-pi-setting-up

**Make sure to use the Raspbian OS instead of NOOBS or this may cause ssh connection issues later.**
### Reformatting the microSD
In the case where an old pi is being used, there is a chance that the files on the microSD card may be corrupt. In this case, the microSD will have to be formatted. Follow the instructions on this page: https://projects.raspberrypi.org/en/projects/raspberry-pi-setting-up/2

Note that a microSD to SD adapter may be needed to connect the microSD to your computer.
### Installing Raspbian OS
Once the Raspbian archive file has been downloaded, extract the disk image file to your computer (not to the microSD).

Flashing this disk image will differ based on your computer's OS. This website covers macOS & Windows: https://howchoo.com/g/ywmxmza2ndf/raspbian-buster-install-or-upgrade

**Do not remove the microSD before enabling ssh.**

### Enabling SSH
It would be more convenient to access the pi from a computer rather than connecting a separate keyboard, mouse, and monitor directly to it. To access it from your computer, ssh will be used. Put simply, ssh allows for remotely access another computer from your own.

To enable ssh on the pi, navigate to the root (highest level) directory of the microSD and create an empty file called `ssh`.

**Make sure that the type of this file is not 'text' but instead 'file'.**

To do this, edit the file name and delete the .text part. On Windows, you should get a warning saying changing the file extension may make the file unusable. Click 'yes'.

At this point, you can remove the microSD.

PuTTY is a program that makes using ssh easier. Install it from here: https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html

### Connecting to the Raspberry Pi 2
To remotely connect to the pi, it must first be connected to the internet. This can be done using a wifi chip or an Ethernet cable connecting to an outlet or a router.

You then have to find the IP address of the raspberry pi. There are many ways to do this. One of them is to download the Fing app on your mobile device and run a network scan. You should see the pi under the name 'Raspberry' with its IP below it.

Open PuTTY and go to the session tab.

Enter the pi's IP address into the Host Name (or IP address text box) and click 'open'.

By default, the username should be 'pi' & the password should be 'raspberry'. (This may change in the future).

Congratulations! You now have access to the pi.

Command line access might be enough but in most cases it's better to have an interactive UI. VNC Viewer (https://www.realvnc.com/en/connect/download/viewer/) provides a desktop interface (kinda like a VM) for the pi.

Once it's installed, follow these instructions (https://www.raspberrypi.org/documentation/remote-access/vnc/) to enable VNC server on the pi and use its IP address to launch the desktop.
