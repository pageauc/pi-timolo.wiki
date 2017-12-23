* [Quick Install](https://github.com/pageauc/pi-timolo/wiki/How-to-Install-or-Upgrade#quick-install)  
* [Upgrade](https://github.com/pageauc/pi-timolo/wiki/How-to-Install-or-Upgrade#upgrade)   
* [Minimal Install](https://github.com/pageauc/pi-timolo/wiki/How-to-Install-or-Upgrade#minimal-upgrade)  
* [Manual Install](https://github.com/pageauc/pi-timolo/wiki/How-to-Install-or-Upgrade#manual-install) 
* [Update Firmware](https://github.com/pageauc/pi-timolo/wiki/How-to-Install-or-Upgrade#update-firmware-optional)  
* [Test Run pi-timolo](https://github.com/pageauc/pi-timolo/wiki/How-to-Install-or-Upgrade#test-run-pi-timolo)  
* [Turn Off Camera LED](https://github.com/pageauc/pi-timolo/wiki/How-to-Install-or-Upgrade#turn-off-camera-led)  

### Quick Install
**Step** 1 Highlight curl command in code box below using mouse left button. Right click mouse in highlighted area and Copy.   
**Step 2** On RPI putty SSH or terminal session right click, select paste then Enter to download and run script.   

    curl -L https://raw.github.com/pageauc/pi-timolo/master/source/pi-timolo-install.sh | bash  

Command above will perform the following

* Create a ~/pi-timolo folder if it Does Not Exist   
* wget pi-timolo files from GitHub Repo
* Update executable permissions
* Perform a RPI ***apt-get update*** and ***apt-get upgrade***
* Install/upgrade Required Dependencies
* install plugins if not already installed. Note: Delete/rename plugin to download a fresh copy.
* Install rclone into /usr/bin if not already installed 

### Upgrade
To upgrade an existing pi-timolo installation you can
* Rerun [Quick](https://github.com/pageauc/pi-timolo/wiki/How-to-Install-or-Upgrade#quick-install) or
[Manual Install](https://github.com/pageauc/pi-timolo/wiki/How-to-Install-or-Upgrade#manual-install)   
* [Run Menubox.sh](https://github.com/pageauc/pi-timolo/wiki/How-To-Run-menubox.sh) and select UPGRADE option from Main Menu.  

***Note*** An upgrade will Not overwrite existing configuration files. Latest GitHub versions will be copied with ***new*** in the filename.  If there are significant changes you will need to copy the newer configuration file and restore any customization settings.     
To ***upgrade a plugin(s)*** delete/rename the desired plugin filename and run upgrade

### Manual Install
if you wish to review install script prior to execution

    cd ~
    wget https://raw.github.com/pageauc/pi-timolo/master/source/pi-timolo-install.sh
    chmod +x pi-timolo-install.sh
    ./pi-timolo-install.sh

### Minimal Upgrade

If you are just interested in a minimal upgrade (must have pi-timolo previously installed) from a logged in ssh or terminal session execute the following commands.

    cd ~/pi-timolo
    cp config.py config.py.old
    wget -O config.py https://raw.github.com/pageauc/pi-timolo/master/source/config.py
    wget -O pi-timolo.py https://raw.github.com/pageauc/pi-timolo/master/source/pi-timolo.py   

Edit config.py to transfer any customized settings from config.py.old

### Update Firmware (optional)

***IMPORTANT:***  pi-timolo.py release 4.50 or greater fixes problems with green or tinted images.  If you are still experiencing issues with pi-camera images you may want to update the raspberry pi firmware using the following command.  Caution You should Backup any essential files if needed. Make sure Raspberry Pi has internet access.  From a SSH console or desktop terminal session execute the following command to update firmware.  If the firmware is out of date you will be asked to upgrade or you will just get a message that you have the latest firmware.

    sudo rpi-update   

If an update was done then reboot and perform a raspberry pi update and upgrade

    sudo apt-get update
    sudo apt-get upgrade

### Test Run pi-timolo

To Run pi-timolo perform the following commands.    

    cd ~/pi-timolo
    ./pi-timolo.py

Verify motion (per screen log entries) then ctrl-c to exit pi-timolo.py. This will create any required image storage folder(s) per settings in config.py (default motion only with timelapse disabled)     

Edit config.py file using nano editor to change any desired settings per code comments.

    nano config.py

ctrl-x y to Save  
Test edit changes.

    ./pi-timolo.py



### Turn Off Camera LED
The default is for the Camera LED to be on when taking images.  To disable the camera LED you need to edit the /boot/config.txt file

    sudo nano /boot/config.txt

Using the nano editor add the following line to the end of the file.

    disable_camera_led=1

ctrl-x y to save change then reboot the Raspberry Pi for the change to take effect.

[How to Run Menubox.sh](https://github.com/pageauc/pi-timolo/wiki/How-To-Run-menubox.sh)

[How to Troubleshoot Basic Problems](https://github.com/pageauc/pi-timolo/wiki/Basic-Trouble-Shooting)


