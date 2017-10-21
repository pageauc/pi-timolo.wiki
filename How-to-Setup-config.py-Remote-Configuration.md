## How to Setup config.py for Remote Configuration

### Prerequisites
Before doing the steps in this wiki section, make sure that you have successfully performed and configured file gdrive security and file synchronization per 
 
* [How To Setup gdrive Sync](https://github.com/pageauc/pi-timolo/wiki/How-to-Setup-pi-timolo-gdrive-sync)
* [How to Automate gdrive with sync.sh](https://github.com/pageauc/pi-timolo/wiki/sync.sh---Automate-gdrive-Uploads-and-More)

Make sure to test and verify remote file sync of image files is working OK

### Edit sync.sh variables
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
* gdrive will create a folder per the variable REMOTE_CONFIG_DIR setting on the root of the gdrive
* A copy of the config.py called config.py.orig will be saved into the google drive folder created above
* If gdrive was successful in doing the above the a local copy of the REMOTE_CONFIG_DIR variable folder will be created and a config.py.prev will be created into the local folder.
* sync.sh will then check for a remote config.py file in the google drive REMOTE_CONFIG_DIR variable folder
* If remote config.py is found then a copy of the local config.py will be created called config.prev.
* gdrive will then copy the remote config.py down and overwrite the origina ~/pi-timolo/config.py
* If the config.py replacement was successful then the remote config.py will be renamed config.done.  This will indicate to the user that the update was done successfully.
* The REMOTE_CONFIG_DIR variable folder will then be synced with the associated remote google drive folder
* pi-timolo will then be restarted or rebooted depending on the FORCE_REBOOT variable setting.

### How to Remotely Update config.py 
There will be a config.orig on the google drive.  This will be the original config.py that was made when the folder was created.  There will also be a config.py.prev that is a copy of the last changes made to config.py.  The config.done will be the last config.py update.  To force an update of the config.py simply edit one of the above files and after edits rename it to config.py.  The update will happen the next time sync.sh is run as a cron job or manually by the user.  You can also modify one of the orig, prev or done files and rename to config.py.  Once the update is complete the file will be renamed to config.py.done to indicate update was completed.

Review images to verify that updated images per config.py changes are occuring.  If not then you may have to review the config.py setting to verify there are no typo's or errors that would cause pi-timolo.py to have a runtime error.  In that case fix the problem or restore a known good copy until the issue is resolved.
 








