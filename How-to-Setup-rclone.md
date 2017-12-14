* [Quick Install](https://github.com/pageauc/pi-timolo/wiki/How-to-Setup-rclone#quick-install)
* [Introduction](https://github.com/pageauc/pi-timolo/wiki/How-to-Setup-rclone#introduction)  
* [Installation](https://github.com/pageauc/pi-timolo/wiki/How-to-Setup-rclone#how-to-install-rclone)  
* [Configure a Remote Storage Service](https://github.com/pageauc/pi-timolo/wiki/How-to-Setup-rclone#how-to-setup-a-remote-service-using-rclone)   
* [Testing](https://github.com/pageauc/pi-timolo/wiki/How-to-Setup-rclone#how-to-test-rclone)  
* [Automate](https://github.com/pageauc/pi-timolo/wiki/How-to-Setup-rclone#how-to-automate-rclone)  

***NOTICE:***  rclone is now the current pi-timolo default installed by pi-timolo-install.sh. If previous /usr/local/bin/gdrive file exist is will remain. If rclone not already installed see [install](https://github.com/pageauc/pi-timolo/wiki/How-to-Setup-rclone#how-to-install-rclone) and [configure](https://github.com/pageauc/pi-timolo/wiki/How-to-Setup-rclone#how-to-setup-a-remote-service-using-rclone) rclone per instructions below.

### Quick Install (if not already installed by pi-timolo-install.sh)
Copy and paste curl command below into logged in RPI putty SSH session

    curl -L https://raw.github.com/pageauc/pi-timolo/master/source/rclone-install.sh | bash

### Introduction
Rclone is a command line program to sync files and directories to and from many remote storage services. This utility can be used to update pi-timolo media folders/files to one or more remote services. For more information about rclone See  
 https://rclone.org/ and/or https://github.com/ncw/rclone
    
### How to Install rclone
The rclone-install.sh script is downloaded with the pi-timolo-install.sh script but is currently not automatically installed. To run the install script from pi-timolo folder, execute the following commands

    cd ~/pi-timolo
    ./rclone-install.sh
    
To install a remote storage service, follow [wiki](https://github.com/pageauc/pi-timolo/wiki/How-to-Setup-rclone#how-to-configure-a-remote-service-using-rclone) or basic script instructions after install is complete. ***Note*** Instructions were tested with google drive. You will need to follow slightly different prompt instructions for other remote storage services.

***Manual Install***   
You can also download it separately using wget and manually install.  This allows you to inspect script before executing.

    wget -O rclone-install.sh -q --show-progress https://raw.github.com/pageauc/pi-timolo/master/source/rclone-install.sh
    chmod +x rclone-install.sh
    ./rclone-install.sh

***Upgrade***
To upgrade/repair existing installation specify any parameter eg.

    ./rclone-install.sh upgrade 

### How to Configure a remote service using rclone
To configure one rclone remote storage service on a raspbery pi computer follow the steps below.  If a service is already installed you will see an interactive configuration menu that allows you to change/remove existing service(s) or add a new one.

***Example Steps for Google Drive***    
1 Open putty SSH login session to Raspberry Pi and execute command below, then follow ***rclone config*** interactive prompts. You will be required to have a login account on the remote storage service.

      rclone config

2 Select new, At ***name>*** enter service name eg gdmedia, At ***Storage>*** enter number for google drive   
3 Follow prompts and accept defaults where appropriate.  
4 At ***Use auto config?*** select n  
5 rclone will display a long url at ***link:*** prompt.    
6 On RPI SSH session, click and hold left mouse button and highlight https url after ***link:*** (do not press enter key)    
7 On computer web browser that is logged into service, right click, paste and go on browser url bar.  
8 On computer web browser service security web page, Select user if appropriate then confirm access. An Long verification code will be displayed. Use Mouse to highlight and copy verification code    
9 On RPI SSH session right click at prompt ***Enter verification code>*** and paste verification code, Enter to accept
10 Select n for Configure this as a team drive?
11 Review and accept when prompted.
 
For more details see [https://rclone.org/drive/](https://rclone.org/drive/)

### How to Test rclone
To test connection to remote service. Execute the following command where ***gdmedia:*** is the name you gave your remote storage service. After a short delay this will list the files and folders in the root of your remote drive. ***Note*** Remote Paths are specified as ***remote:path*** where ***remote:*** is name you gave remote storage service. 

list All files on remote storage service

    rclone ls gdmedia:

list directories

    rclone lsd gdmedia:

To get command help, type ***rclone*** with no parameters or ***rclone --help***

***Example sync*** 
From RPI Folder media/motion
To remote service name gdmedia: and media/motion folder

    rclone sync -v /home/pi/pi-timolo/media/motion gdmedia:media/motion

***Important*** If the media/motion folder has a large number of files and you just want recent status then edit pi-timolo config.py motionRecentMax= variable to required recent entries. Then rclone the media/recent/motion folder or whatever foldermotionRecentDir = variable is set to. 

### How to Automate rclone

To avoid multiple instances of rclone running, create a small batch file called rclone-sync.sh per script commands below. Use copy and paste into a nano editor. Edit the variables as required.

    cd ~/pi-timolo
    nano rclone-sync.sh

Copy and paste the code below into nano editor.

    #!/bin/bash
    echo "$0 ver 1.0  written by Claude Pageau"
    if pidof -o %PPID -x "rclone-sync.sh"; then
        echo "WARN  - rclone sync already running. Only one allowed."
        exit 1
    fi

    localSyncDir="/home/pi/pi-timolo/media/recent/motion"
    remoteSyncDir="media/recent/motion"
    rcloneName="gdmedia"

    /usr/bin/rclone sync -v $remoteSyncDir $rcloneName:$remoteSyncDir

ctrl-x y to save and exit nano editor

Change rclone-sync.sh permissions to executable

    chmod +x rclone-sync.sh

Test script. You should see sync progress

    ./rclone-sync.sh

The best way to automate rclone is to add a crontab entry to run rclone-sync.sh at regular intervals. See example below

    sudo crontab -e
    
Add entry to the crontab similar to below. If using nano ctrl-x y to save changes and exit.

    */5 * * * * /home/pi/pi-timolo/rclone-sync.sh > /dev/null

This will run rclone-sync.sh every five minutes and make the remote folder identical to the source folder.  You can change the frequency to what every you like.  Just make sure you leave enough time to upload files. 
