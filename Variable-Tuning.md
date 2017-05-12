## pi-timolo.py Tuning

pi-timolo.py variables are stored in the config.py file.  Use nano or menubox.sh to edit the variables

    cd ~/pi-timolo
    nano config.py

press ctrl-x y to save changes.

### config.py Template Files
Two config.py templates are installed.
* config.py.stream uses video streaming thread for motion detection (best with quad core)
* config.py.default uses normal picamera image capture for motion detection and is less resource intensive for single core RPI's   

Make a backup of config.py then copy a template over the original config.py per example below

    cd ~/pi-timolo.py  
    cp config.py config.py.bak  
    cp config.py.stream config.py     

Note: use nano to reinstate any customized settings

### Tuning Day Night Settings

Day/Night transitions may need to be tuned in order to avoid over bright or over dark changes during lighting changes. 


