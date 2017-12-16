## pi-timolo Wiki Home  
### Raspberry (Pi) - (Ti)melapse, (Mo)tion, (Lo)wlight  
#### More Details at [Github Repo](https://github.com/pageauc/pi-timolo) and [YouTube Videos](https://www.youtube.com/playlist?list=PLLXJw_uJtQLa11A4qjVpn2D2T0pgfaSG0)
* [Introduction](https://github.com/pageauc/pi-timolo/wiki/Introduction)    
* [Prerequisites](https://github.com/pageauc/pi-timolo/wiki/Prerequisites)  
* [How To Install or Upgrade pi-timolo](https://github.com/pageauc/pi-timolo/wiki/How-to-Install-or-Upgrade)
* [Basic Troubleshooting]( https://github.com/pageauc/pi-timolo/wiki/Basic-Trouble-Shooting)      
* [How To Customize Configuration Settings](https://github.com/pageauc/pi-timolo/wiki/Customize-Configuration)
* [How to Tune config.py Settings](https://github.com/pageauc/pi-timolo/wiki/Variable-Tuning)
* [How To Remotely Manage config.py Settings](https://github.com/pageauc/pi-timolo/wiki/How-to-Setup-config.py-Remote-Configuration)
* [How to Use Plugins](https://github.com/pageauc/pi-timolo/wiki/How-to-Use-Plugins)
* [How To Run menubox.sh Admin Menu](https://github.com/pageauc/pi-timolo/wiki/How-To-Run-menubox.sh)
* [How To Run on Boot](https://github.com/pageauc/pi-timolo/wiki/How-to-Run-pi-timolo-on-Boot)
* [How To View Files via Webserver](https://github.com/pageauc/pi-timolo/wiki/Access-images-via-webserver) 
* [How To Make a Timelapse Video](https://github.com/pageauc/pi-timolo/wiki/How-to-Make-a-Timelapse-Video-from-Images)
* [How To Join or Convert h264 Videos to MP4](https://github.com/pageauc/pi-timolo/wiki/How-to-Convert-h264-video-to-MP4)  
* [How to Setup rclone](https://github.com/pageauc/pi-timolo/wiki/How-to-Setup-rclone)    
* [How To Setup google drive sync using gdrive](https://github.com/pageauc/pi-timolo/wiki/How-to-Setup-pi-timolo-gdrive-sync)
* [How To Automate gdrive with sync.sh](https://github.com/pageauc/pi-timolo/wiki/sync.sh---Automate-gdrive-Uploads-and-More)
* [How To Mount USB External Storage Device](https://github.com/pageauc/pi-timolo/wiki/How-to-mount-external-storage-drive)
* [How To Mount a Network Share](https://github.com/pageauc/pi-timolo/wiki/How-to-Mount-a-Network-Share)
* [How To Re Purpose sync.sh](https://github.com/pageauc/pi-timolo/wiki/Instructions-to-Re-Purpose-sync.sh) 
* [Utilities Summary](https://github.com/pageauc/pi-timolo/wiki/Utilities)    
* [GitHub Repo](https://github.com/pageauc/pi-timolo)
  
## Easy Install Instructions 
Step 1 Highlight curl command in code box below using mouse left button. Right click mouse in highlighted area and Copy.     
Step 2 On RPI putty SSH or terminal session right click, select paste then Enter to download and run script.  

    curl -L https://raw.github.com/pageauc/pi-timolo/master/source/pi-timolo-install.sh | bash

The command should download and execute the github install.sh script for pi-timolo.   
***IMPORTANT*** The pi-timolo-install.sh does a Raspbian apt-get update and upgrade. if you have not recently done this, it could take a while ......

### or Manual Installation

    cd ~
    wget https://raw.github.com/pageauc/pi-timolo/master/source/pi-timolo-install.sh
    chmod +x pi-timolo-install.sh
    ./pi-timolo-install.sh

NOTE : You may delete (rm) the /home/pi/pi-timolo-install.sh file once install is complete.  
To Run pi-timolo perform the following commands.  This will create required 
image storage folder(s).    

    cd ~/pi-timolo
    ./pi-timolo.py

Verify motion (per console verbose log entries) then ctrl-c to exit pi-timolo.py
Edit config.py and .conf files using menubox.sh or nano editor to change settings per comments. You may want to make a backup of the original file.

    ./menubox.sh
    nano config.py

ctrl-x y to Save configuration changes then test the changes.

    ./pi-timolo.py 

See sidebar or menu links above for further setup and configuration details.

Good Luck
Claude Pageau 

