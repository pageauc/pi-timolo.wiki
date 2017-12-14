* [Quick Install](https://github.com/pageauc/pi-timolo/wiki/How-to-Install-or-Upgrade#quick-install)  
* [Minimal Install](https://github.com/pageauc/pi-timolo/wiki/How-to-Install-or-Upgrade#minimal-upgrade)  
* [Manual Install](https://github.com/pageauc/pi-timolo/wiki/How-to-Install-or-Upgrade#manual-install)  
* [Update Firmware](https://github.com/pageauc/pi-timolo/wiki/How-to-Install-or-Upgrade#update-firmware-optional)  
* [Run pi-timolo](https://github.com/pageauc/pi-timolo/wiki/How-to-Install-or-Upgrade#run-pi-timolo)  
* [Upgrade](https://github.com/pageauc/pi-timolo/wiki/How-to-Install-or-Upgrade#upgrade)  
* [Turn Off Camera LED](https://github.com/pageauc/pi-timolo/wiki/How-to-Install-or-Upgrade#turn-off-camera-led)  

### Quick Install
For easy pi-timolo install onto raspbian Raspberry Pi Computer.

    curl -L https://raw.github.com/pageauc/pi-timolo/master/source/pi-timolo-install.sh | bash  

From a computer logged into the RPI via ssh(Putty) session use mouse to highlight command above, right click, copy.
Then select ssh(Putty) window, mouse right click, paste. The command will download and execute the GitHub pi-timolo-install.sh script.  Note Internet connection required.

### Minimal Upgrade

If you are just interested in a minimal upgrade (must have pi-timolo previously installed) from a logged in ssh or terminal session execute the following commands.

    cd ~/pi-timolo
    cp config.py config.py.old
    wget -O config.py https://raw.github.com/pageauc/pi-timolo/master/source/config.py
    wget -O pi-timolo.py https://raw.github.com/pageauc/pi-timolo/master/source/pi-timolo.py   

Edit config.py to transfer any customized settings from config.py.old

### Manual Install
if you wish to review install script prior to execution

    cd ~
    wget https://raw.github.com/pageauc/pi-timolo/master/source/pi-timolo-install.sh
    chmod +x pi-timolo-install.sh
    ./pi-timolo-install.sh

pi-timolo-install.sh will perform the following
* wget pi-timolo files from GitHub Repo
* Update executable permissions
* Perform a RPI apt-get update and upgrade
* install required dependencies
* Install gdrive into /usr/local/bin

### Update Firmware (optional)

***IMPORTANT:***  pi-timolo.py release 4.50 or greater fixes problems with green or tinted images.  If you are still experiencing issues with pi-camera images you may want to update the raspberry pi firmware using the following command.  Caution You should Backup any essential files if needed. Make sure Raspberry Pi has internet access.  From a SSH console or desktop terminal session execute the following command to update firmware.  If the firmware is out of date you will be asked to upgrade or you will just get a message that you have the latest firmware.

    sudo rpi-update   

If an update was done then reboot and perform a raspberry pi update and upgrade

    sudo apt-get update
    sudo apt-get upgrade

### Run pi-timolo

To Run pi-timolo perform the following commands.    

    cd ~/pi-timolo
    ./pi-timolo.py

Verify motion (per screen log entries) then ctrl-c to exit pi-timolo.py. This will create any required image storage folder(s) per settings in config.py (default motion only with timelapse disabled)     

****NOTE:*** If you are running Jessie Lite and get an error regarding fonts then this may be due to the upgrade.  Reboot
and rerun install for font dependencies per command below

    sudo apt-get install -yq fonts-freefont-ttf

Edit config.py file using nano editor to change any desired settings per code comments.

    nano config.py

ctrl-x y to Save  
Test edit changes.

    ./pi-timolo.py

### Upgrade
You can either rerun the setup above or run the pi-timolo-install.sh from the pi-timolo folder  
Note: The existing config.py will be saved to config.py.orig and will be updated with the latest github config.py. Any customization will be overwriten.  Previous customized config.py backups will be saved initially as a .orig and subsequently as a .prev file extenstions.
* If the config.py.orig already exists then a config.py.prev will save a copy of the current config.py.  
* If no new global variables are in the new update then you can restore the orig or prev file to overwrite the config.py 

To restore most recent config.py from backup
    
    cd ~/pi-timolo  
    cp config.py.prev config.py

This will restore the most recent config.py customizations.  
Note if global variables have been added then you may get an error message.  You will then need to customize the latest pi-timolo GitHub config.py version with custom settings in backup config.py.prev or config.py.orig

### Turn Off Camera LED
The default is for the Camera LED to be on when taking images.  To disable the camera LED you need to edit the /boot/config.txt file

    sudo nano /boot/config.txt

Using the nano editor add the following line to the end of the file.

    disable_camera_led=1

ctrl-x y to save change then reboot the Raspberry Pi for the change to take effect.

[How to Run Menubox.sh](https://github.com/pageauc/pi-timolo/wiki/How-To-Run-menubox.sh)

[How to Troubleshoot Basic Problems](https://github.com/pageauc/pi-timolo/wiki/Basic-Trouble-Shooting)


