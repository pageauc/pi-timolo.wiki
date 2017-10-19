### Hardware

You must have a raspberry pi model A, A+, B, B+, B-2 or 3 with the latest raspbian build
and a pi camera module installed and working. There are several tutorials
showing how to install and setup the pi camera module. See Typical instructions and How To video here https://www.raspberrypi.org/documentation/usage/camera/ 

### User Level
This wiki assumes the user knows how to
* Use SSH (Putty) terminal connection to the RPI on a local area network
* Familiar with using the Raspberry pi nano or similar text editor 
* Familiar with how to cut and paste data from/to command line, nano or similar text editor using a logged in ssh (putty) or desktop terminal session. 

### Internet
The pi-timolo-install.sh setup and sync.sh require an operational internet connection via wifi
or wired connection. Wifi needs to be setup to work on boot with no desktop in
order for the camera to optionally sync unattended with your google drive.  

### Misc
I have written the pi-timolo python script and bash sync scripts to make it
somewhat independent of the folder names etc. This minimizes hard coding
folder names in the scripts. If you run the script manually from the
command line then settings, then logging activity information can be enabled to display status and error information on the console.

[Installation or Upgrade](https://github.com/pageauc/pi-timolo/wiki/How-to-Install-or-Upgrade)