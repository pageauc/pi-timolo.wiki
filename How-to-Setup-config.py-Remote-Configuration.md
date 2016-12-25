##How to Setup config.py Remote Configuration
sync.sh can remotely manage config.py variable settings file for pi-timolo.py via gdrive and your google drive.  This allows changing config.py settings on your google drive and remotely updating the camera.  This is useful if you have a camera that is in a remote location.  Note the camera must have an internet connection for this to work.

Edit sync.sh using nano editor (or similar)

    cd ~/pi-timolo
    nano sync.sh

Change the following variables per comments

    # ------------------ Remote Sync Config Settings -------------------
    # Remote configuration will copy a new configuration file from remote google drive 
    # to local pi-timolo config.py file and restart pi-timolo.
    REMOTE_CONFIG_ON=true                  # true - Check for remote config file and install, false - Ignore Checking
    REMOTE_CONFIG_DIR='sync_config_cam1'   # Remote Config Folder on google drive (Will be Created if Does Not Exist)
    REMOTE_CONFIG_FILE='config.py'         # Name of new pi-timolo config file on google drive
    LOCAL_CONFIG_FILE='config.py'          # pi-timolo configuration variables file (default)
 
Note you can specify a unique identifier.  This folder will automatically be created in the remote google drive root folder and a corresponding local folder in pi-timolo folder.  You can leave the last two settings as default.
Run sync.sh per

    cd ~/pi-timolo
    ./sync.sh

This will run sync.sh and perform the following
* if a local folder in ~/pi-timolo does not exist then sync.sh will create a google drive folder per REMOTE_CONFIG_DIR variable setting.
* gdrive will create a folder per the variable REMOTE_CONFIG_DIR setting off the root of the gdrive






