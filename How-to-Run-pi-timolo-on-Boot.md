pi-timolo.sh is a bash script that runs pi-timolo.py as a background task after a short wait period.  If the script is run a second time it will display the pid of the background task.  pi-timolo.sh can be edited using nano to send verbose logging to a log file when running as a background task.  See code comments for changing the default behavior.  Default is no redirection of verbose logging. There is a 10 second wait in the script to allow time for startup services to complete before starting pi-timolo.py This can be increased if there is a problem.    
IMPORTANT: Change the config.py variable verbose=False to supress console messages, otherwise messages will be sent to the foreground console session and may cause problems.

Make sure the files in pi-timolo are all owned by pi before running process in background as user pi.  To change ownership execute the following command

    sudo chown -R pi:pi /home/pi/pi-timolo/*
    ls -Rl /home/pi/pi-timolo | more

To auto launch pi-timolo.py on boot-up of raspberry pi perform the following

    sudo nano /etc/rc.local
    
In nano add the following command to the rc.local file just before the exit 0 command.  This will launch pi-timolo and the webserver in the background running under the pi user (not root).  Note the webserver startup is optional.

    su pi -c "/home/pi/pi-timolo/pi-timolo.sh start > /dev/null 2>&1"
    su pi -c "/home/pi/pi-timolo/webserver.sh start > /dev/null 2>&1"
   
ctrl-x y to save and exit nano editor

Reboot RPI and test operation by triggering motion and checking images are
successfully saved to your motion or timelapse folder.  

    sudo reboot

Login and check if pi-timolo.sh and or webserver is running or verify they are running under pi user

    ps -ef | grep python | grep -v grep

Should this not be the case you can try to start pi-timilo.sh with a cronjob

    sudo crontab -e

Then add these lines to the end of the file and press enter:

    @reboot su pi -c "/home/pi/pi-timolo/pi-timolo.sh start > /dev/null"
    @reboot su pi -c "/home/pi/pi-timolo/webserver.sh start > /dev/null"

To stop the pi-timolo and or webserver background task.

    cd ~/pi-timolo
    ./pi-timolo.sh stop 
    ./webserver.sh stop

You can also do this using [menubox.sh](https://github.com/pageauc/pi-timolo/wiki/Utilities)


Trouble shoot problems as required.

[How to View Folder Content via webserver](https://github.com/pageauc/pi-timolo/wiki/Access-images-via-webserver)