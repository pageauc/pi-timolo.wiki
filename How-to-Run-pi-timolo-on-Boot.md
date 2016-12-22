pi-timolo.sh is a bash script that runs pi-timolo.py as a background task after a short wait period.  If the script is run a second time it will display the pid of the background task.  pi-timolo.sh can be edited using nano to send verbose logging to a log file when running as a background task.  See code comments for changing the default behavior.  Default is no redirection of verbose logging. There is a 10 second wait in the script to allow time for startup services to complete before starting pi-timolo.py This can be increased if there is a problem.    
IMPORTANT: Change the config.py variable verbose=False to supress console messages, otherwise messages will be sent to the foreground console session and may cause problems.

To auto launch pi-timolo.py on boot-up of raspberry pi perform the following

    sudo nano /etc/rc.local
    
Add the following command just before the exit 0 command

    /home/pi/pi-timolo/pi-timolo.sh start

or optionally start the webserver on boot as well

    /home/pi/pi-timolo/webserver.sh start
    
ctrl-x y to save and exit nano editor

Reboot RPI and test operation by triggering motion and checking images are
successfully saved to your motion or timelapse folder.  

    sudo reboot

Login and check if pi-timolo.sh is running by executing

    cd ~/pi-timolo
    ./pi-timolo.sh 

To stop the pi-timolo background task.

    cd ~/pi-timolo
    ./pi-timolo.sh stop 


Trouble shoot problems as required.