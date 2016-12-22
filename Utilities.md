There are several utilities included with pi-timolo

### pi-timolo-install.sh
This bash script automates the install of pi-timolo files and permissions.  It will perform
a RPI raspbian system apt-get update and upgrade so if these have not been run for a while it may take some time.   
For Easy install of PI-TIMOLO onto a raspbian RPI.   
From a computer logged into the RPI via ssh(Putty) session use mouse to highlight command below, right click, copy. Then
Select ssh(Putty) window then mouse right click, paste.  The command should download and execute the install github install.sh script for pi-timolo.

    curl -L https://raw.github.com/pageauc/pi-timolo/master/source/install.sh | bash

See [Detailed instructions here](https://github.com/pageauc/pi-timolo/wiki/How-to-Install-or-Upgrade)

### pi-timolo.sh
This is a bash script that launches pi-timolo.py as a background task.  It can be run from a ssh session (Note once running the ssh session can be closed and pi-timolo.py will run as a background task until the process is killed or RPI is rebooted.

    ./pi-timolo.sh start
 
Alternatively pi-timolo.sh can also be setup to run on automatically when the RPI is booted up.  This is done
by using nano editor to add an entry in the /etc/rc.local per the following

    sudo nano /etc/rc.local

Use nano editor to add a new entry just before the exit 0 per the following. Then ctrl-x y to save

    #
    # By default this script does nothing.

    /home/pi/pi-timolo/pi-timolo.sh start
    exit 0

To stop the background pi-timolo.py program.  At a logged in ssh or terminal session

    cd ~/pi-timolo
    ./pi-timolo.sh stop

or to check status

    ./pi-timolo
   
See detailed [Run on Boot instructions here](https://github.com/pageauc/pi-timolo/wiki/How-to-Run-pi-timolo-on-Boot)

### sync.sh
Uses gdrive to push (sync) local files to a folder on the users google drive. This script can also be re purposed to sync files other than pi-timolo images.   
See [instructions here on How to Setup gdrive Sync](https://github.com/pageauc/pi-timolo/wiki/How-to-Setup-pi-timolo-gdrive-sync).

### webserver.py
This is a LAN (local area network) console web server. Access the web root images from another computer on the same LAN via it's web browser. Note: Selecting a folder link on the right side listing will open a new browser in the selected folder.  The original tab will stay open.  There is no backward navigation so close tabs when you are done or switch between browser tabs as desired.

####Edit Settings
To customize settings, edit (eg nano) the webserver.py script to change variables like folder path, sort order, web port number (default 8080), max images to list Etc. per script variable comments.    
Note: The web_server_root can be a older path relative to the location of webserver.py (eg motion or motion/cam1) or a full path eg (/home/pi/pi-timolo/motion/cam1)

####Test webserver
To test settings, access the RPI via SSH or Desktop terminal session and change directory to the location of the webserver.py (default is /home/pi/pi-timolo) and start the webserver per the following command.  Make sure there are more than two jpg files in the web_server_root folder.   

    ./webserver.py

Note: This will NOT run webserver.py in the background so if the terminal session is closed the webserver will stop.  See webserver.sh below for running webserver.py as a background daemon.   

####How To Access the webserver
On another computer on the same network, open a web browser and access the rpi web server by entering the RPI's IP address and port in the URL box of the browser.  Eg. http://192.168.1.123:8080  If you are not sure of your IP address you can use the myip.sh script or the raspbian ifconfig command.   
Note - The page defaults to refresh every 120 seconds.  To view an image select an image url on right side panel Listing and it will be displayed in the left side panel.

### webserver.sh
This script will run webserver.py as a background task daemon.  Make sure webserver.py runs properly before running webserver.sh.  In a console terminal session execute

    ./webserver.sh start

This will start webserver.py as a background task and display status and PID number.  You can then close the console session and the webserver will continue to run.   
To stop the webserver.sh background task execute

    ./webserver.sh stop

To just check status execute command with no parameters

    ./webserver.sh

Do not try to run webserver.py once webserver.sh has been started in the background or you will get a socket.error address already in use message.   
Of course if you want more than one webserver.py you can make a copy of webserver.py eg

    cp webserver.py webserver_1.py

You can then edit it to set a different socket eg 8081 and folder so you can have two or more webserver processes running.  Of course you would have to copy and edit a complementary webserver.sh script to run it as a background process.

### makemovie.sh
This creates a timelapse movie from images.  It uses avconv to create an mp4 or avi timelapse movie from jpg files in specified folder default (timelapse). Use nano editor to change script variables per your needs.   
For [details see makemovie.sh code here](https://github.com/pageauc/pi-timolo/blob/master/source/makemovie.sh)

### makedailymovie.sh
Similar to make movie but creates mp4 or avi movies with a unique date/time file names. This is designed to be run from a crontab and is written to work with external share or remote mount. default is local daily_movie. Movie is created in /home/pi/pi-timolo folder and can then be copied to specified folder_destination that can be local or network.    
See [script code here for details](https://github.com/pageauc/pi-timolo/blob/master/source/makedailymovie.sh)

### mvleavelast.sh
This script will move files from the local SD card images folder to a remote network share mount excluding the most recent file since it still might be updating.  This avoids a pi-timolo.py crash  
Note xbmc in the example below is a folder mounted on a remote disk drive share.  You can mount the external share by adding the appropriate entry to the /etc/fstab   
See [code here for details](https://github.com/pageauc/pi-timolo/blob/master/source/mvleavelast.sh)

### myip.sh
Displays active ip addresses of the Raspberry pi wlan and eth (needed if you access webserver.py).  Note you can also use the raspbian ifconfig command. Usage from ssh or terminal shell
  
    ./myip.sh 


