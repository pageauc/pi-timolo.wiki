##How to View Images via webserver

### webserver.py
This is a LAN (local area network) console web server. Access the web root images from another computer on the same LAN via it's web browser. Note: Selecting a folder link on the right side listing will open a new browser in the selected folder.  The original tab will stay open.  There is no backward navigation so close tabs when you are done or switch between browser tabs as desired.

####Edit Settings
To customize settings, edit (eg nano) the webserver.py script to change variables like folder path, sort order, web port number (default 8080), max images to list Etc. per script variable comments.    
Note: The web_server_root can be a older path relative to the location of webserver.py (eg motion or motion/cam1) or a full path eg (/home/pi/pi-timolo/motion/cam1)

There is a setting to limit the max number of files to show in the right pane listing.  This feature works better if sorted by date descending (default) or by filename if named by number not date.  That way you can browse the last 100 .. 200 or so images Up to 500 works OK as well,  Note with a long list you may want to turn off refresh or set to a longer time period.  Default is 120 seconds.   Also you can setup a second web server by copying the existing webserver.py and sh to another name eg webserver-mo.py and sh.  Change the web_server_root and port number different from the first one.  You can then have two web servers pointing at two locations if you wish.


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
