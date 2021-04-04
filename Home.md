## PI-TIMOLO - WIKI HOME  [![Mentioned in Awesome <INSERT LIST NAME>](https://awesome.re/mentioned-badge.svg)](https://github.com/thibmaek/awesome-raspberry-pi)
### Raspberry (Pi) - (Ti)melapse, (Mo)tion, (Lo)wlight - [Program Features](https://github.com/pageauc/pi-timolo/wiki/Introduction#program-features) 
### More Details at [Github Repo](https://github.com/pageauc/pi-timolo) and [YouTube Videos](https://www.youtube.com/playlist?list=PLLXJw_uJtQLa11A4qjVpn2D2T0pgfaSG0)
* [Introduction](https://github.com/pageauc/pi-timolo/wiki/Introduction)    
* [Prerequisites](https://github.com/pageauc/pi-timolo/wiki/Prerequisites)  
* [How To Install or Upgrade](https://github.com/pageauc/pi-timolo/wiki/How-to-Install-or-Upgrade)
* [How to Run pi-timolo from a drive mnt](https://github.com/pageauc/pi-timolo/wiki/How-to-Run-Pi-Timolo-from-Another-Directory-Path)  
* [How To Customize Configuration Settings](https://github.com/pageauc/pi-timolo/wiki/Customize-Configuration)
* [How to Take Panoramic Images](https://github.com/pageauc/pi-timolo/wiki/Panoramic-Images-Stitching-Feature)   
* [How to Run user_motion_code.py When Motion Tracking Triggered](https://github.com/pageauc/pi-timolo/wiki/How-to-Run-Your-Own-Script-after-Motion-Tracking-Activated)
* [How to Align Camera for Motion Tracking Area](https://github.com/pageauc/pi-timolo/wiki/How-to-Align-Camera-for-Motion-Tracking-Stream-Area) 
* [How to Use Schedule StartAt Settings](https://github.com/pageauc/pi-timolo/wiki/How-to-Schedule-Motion,-Timelapse-or-VideoRepeat)
* [Basic Troubleshooting]( https://github.com/pageauc/pi-timolo/wiki/Basic-Trouble-Shooting)      
* [How to Tune config.py Settings](https://github.com/pageauc/pi-timolo/wiki/Variable-Tuning)
* [How To Run menubox.sh Admin Menu](https://github.com/pageauc/pi-timolo/wiki/How-To-Run-menubox.sh)
* [How To View Files via Webserver](https://github.com/pageauc/pi-timolo/wiki/Access-images-via-webserver) 
* [How To Make a Timelapse Video](https://github.com/pageauc/pi-timolo/wiki/How-to-Make-a-Timelapse-Video-from-Images)
* [How To Join or Convert h264 Videos to MP4](https://github.com/pageauc/pi-timolo/wiki/How-to-Convert-h264-video-to-MP4)
* [How To Run pi-timolo on Boot](https://github.com/pageauc/pi-timolo/wiki/How-to-Run-pi-timolo-on-Boot)   
* [How to Setup & Run shutdown.py](https://github.com/pageauc/pi-timolo/wiki/How-to-use-shutdown.py) 
* [How to Setup Rclone Media Sync](https://github.com/pageauc/pi-timolo/wiki/How-to-Setup-rclone)    
* [How To use watch-app.sh](https://github.com/pageauc/pi-timolo/wiki/How-to-Setup-config.py-Remote-Configuration)
* [How to Use Plugins](https://github.com/pageauc/pi-timolo/wiki/How-to-Use-Plugins)  
* [How To Mount USB External Storage Device](https://github.com/pageauc/pi-timolo/wiki/How-to-mount-external-storage-drive)
* [How To Mount a Network Share](https://github.com/pageauc/pi-timolo/wiki/How-to-Mount-a-Network-Share)
* [How to Setup Automatic Sub Folder Creation](https://github.com/pageauc/pi-timolo/wiki/How-to-Setup-Automatic-Sub-Folder-Creation)
* [How to Manage Free Disk Space](https://github.com/pageauc/pi-timolo/wiki/How-to-Manage-Disk-Space)
* [Utilities Summary](https://github.com/pageauc/pi-timolo/wiki/Utilities)    
* [GitHub Repo](https://github.com/pageauc/pi-timolo)
  
## Easy Install Instructions 
***Step 1*** Highlight curl command in code box below using mouse left button. Right click mouse in highlighted area and Copy.     
***Step 2*** On RPI putty SSH or terminal session right click, select paste then Enter to download and run script.  

    curl -L https://raw.github.com/pageauc/pi-timolo/master/source/pi-timolo-install.sh | bash

The command should download and execute the github install.sh script for pi-timolo.   
***IMPORTANT*** The pi-timolo-install.sh does a Raspbian apt-get update and upgrade. if you have not recently done this, it could take a while ......

### Manual Install

    cd ~
    wget https://raw.github.com/pageauc/pi-timolo/master/source/pi-timolo-install.sh
    chmod +x pi-timolo-install.sh
    ./pi-timolo-install.sh

### Test Run pi-timolo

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

