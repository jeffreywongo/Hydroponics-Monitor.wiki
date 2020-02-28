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

### Connecting to the Raspberry Pi 2 (Ethernet)
To remotely connect to the pi, it must first be connected to the internet. This can be done using a wifi chip or an Ethernet cable connecting to an outlet or a router.

You then have to find the IP address of the raspberry pi. There are many ways to do this. One of them is to download the Fing app on your mobile device and run a network scan. You should see the pi under the name 'Raspberry' with its IP below it.

Open PuTTY and go to the session tab.

Enter the pi's IP address into the Host Name (or IP address text box) and click 'open'.

By default, the username should be 'pi' & the password should be 'raspberry'. (This may change in the future).

Congratulations! You now have access to the pi.

Command line access might be enough but in most cases it's better to have an interactive UI. VNC Viewer (https://www.realvnc.com/en/connect/download/viewer/) provides a desktop interface (kinda like a VM) for the pi.

Once it's installed, follow these instructions (https://www.raspberrypi.org/documentation/remote-access/vnc/) to enable VNC server on the pi and use its IP address to launch the desktop.

### Connecting to the Raspberry Pi 2 (Wifi)
This will detail how to connect the pi to eduraom. You will need an external monitor/mouse/keyboard connected to the pi to verify if this works (I know it sucks).

To connect the pi to wifi, we have an Eastech wifi adapter (https://www.amazon.com/Wireless-Adapter-150Mbps-Set-Top-Raspberry/dp/B01KWQAQ00/ref=sr_1_3?keywords=eastech+wifi+adapter&qid=1582860661&sr=8-3). We chose this model because it is compatible with the pi out of the box without having to install any drivers.

Two files will be edited. Assuming you have Ethernet access, log into the pi using PuTTY.

Edit the wpa supplicant file with the command `sudo nano /etc/wpa_supplicant/wpa_supplicant.conf`. Within the file, paste the following in the next blank. Fill the `identity` field a gatech email and the `password` field with the matching password.

```
country=US
update_config=1
network={
ssid="eduroam"
scan_ssid=1
key_mgmt=WPA-EAP
eap=PEAP
identity="username@gatech.edu"
password="fakePassword"
phase1="peaplabel=0"
phase2="auth=MSCHAPV2"
}
```
Type `ctrl + x` and type `y` to save the file.

Then, edit the network interface file with the command `sudo nano /etc/network/interfaces`. Within the file, paste the following code:

```
auto wlan0
allow-hotplug wlan0
iface wlan0 inet dhcp
wireless-essid eduroam
wpa-conf /etc/wpa_supplicant/wpa_supplicant.conf
```
Type `ctrl + x` and type `y` to save the file.

Shutdown the pi (don't use reboot command since this can corrupt the SD) with the command `sudo shutdown -h` and give it a few seconds. Once it's off, unplug and reconnect the pi to the power supply.

Open the browser and check if the internet works. To use SSH to access the pi externally, find the IP address assigned to the pi with the command `ifconfig wlan0`. The IP is the `inet` field.