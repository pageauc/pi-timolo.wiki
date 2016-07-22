## Run pi-timolo.py on boot

To auto launch pi-timolo.py on boot-up of raspberry pi perform the following

    sudo nano /etc/rc.local
    
add the following command just before the exit 0 command

    /home/pi/pi-timolo/pi-timolo.sh
    
ctrl-x y to save and exit nano editor

Reboot RPI and test operation by triggering motion and checking images are
successfully saved to your motion folder.  
Trouble shoot problems as required.

    sudo reboot

Login and check if pi-timolo.sh is running by executing

    cd ~/pi-timolo
    ./pi-timolo.sh    