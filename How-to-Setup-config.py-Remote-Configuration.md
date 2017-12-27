## How to Remotely Manage Configuration

### Prerequisites
Before doing the steps in this wiki section, make sure that you have successfully [Configured a remote storage service using rclone](https://github.com/pageauc/pi-timolo/wiki/How-to-Setup-rclone#how-to-configure-a-remote-storage-service)
 
* [How To Setup rclone Sync](https://github.com/pageauc/pi-timolo/wiki/How-to-Setup-rclone#how-to-configure-a-remote-storage-service)
* [How to Automate rclone with watch-app.sh](https://github.com/pageauc/pi-timolo/wiki/How-to-Setup-rclone#how-to-automate-rclone)

### Edit watch-app.sh variables
watch-app.sh can remotely manage config.py and other variable settings file for pi-timolo.py via rclone and your selected remote storage service.  This allows changing config.py and other designated files on tp remotely update settings.  This is useful if you have a camera that is in a remote location.  Note the camera must have an internet connection for this to work.

Edit watch-app.sh using nano editor (or similar)

    cd ~/pi-timolo
    nano watch-app.sh

Edit variables below per comments

    watch_config_on=false    # true=Remotely Manage Files from Remote Storage  false=off
    watch_app_on=false       # true=Monitor watch_app_fname and attempt restart false=off
    watch_reboot_on=false    # true= Reboot RPI If watch_app_fname Down false=0ff

    watch_app_fname="pi-timolo.py"  # Filename of Program to Monitor for Run Status

    rclone_name="gdmedia"       # Name you gave remote storage service

    sync_dir="mycam-conf-sync"  # Name of folder to manage when watch_config_on=true

    # List of files to monitor for updates
    sync_files=("config.py" "pi-timolo.py" "convid.conf" "makevideo.conf" "watch-app-err.log")

ctrl-x y to save nano editor changes
 
***Note*** You can specify a unique identifier for ***sync_dir***. This allows managing multiple configurations eg tx-deck-conf-sync.  This folder will automatically be created locally using copies of files specified in ***sync_files*** with one having a .done and another with a .orig extension.  These will initially be identical.and on remote storage drive root folder with the same name.  You can leave the sync_files settings as default unless you want to be able to remotely edit other pi-timolo files.



Run watch-app.sh per

    cd ~/pi-timolo
    ./watch-app.sh

This will run watch-app.sh and perform the following
* if a local folder in ~/pi-timolo does not exist then watch-app.sh will create a remote drive folder per ***sync_dir***variable setting.
* If Required Create a folder per the variable ***sync_dir** on root of remote storage drive 
* A copy of the config.py called config.py.orig will be saved into the google drive folder created above
* If watch-app.sh was successful in doing the above, then a local copy of the REMOTE_CONFIG_DIR variable folder will be created and a config.py.prev will be created into the local folder.
* sync.sh will then check for a remote config.py file in the google drive REMOTE_CONFIG_DIR variable folder
* If remote config.py is found then a copy of the local config.py will be created called config.prev.
* gdrive will then copy the remote config.py down and overwrite the origina ~/pi-timolo/config.py
* If the config.py replacement was successful then the remote config.py will be renamed config.done.  This will indicate to the user that the update was done successfully.
* The REMOTE_CONFIG_DIR variable folder will then be synced with the associated remote google drive folder
* pi-timolo will then be restarted or rebooted depending on the FORCE_REBOOT variable setting.

### How to Remotely Update config.py 
There will be a config.orig on the google drive.  This will be the original config.py that was made when the folder was created.  There will also be a config.py.prev that is a copy of the last changes made to config.py.  The config.done will be the last config.py update.  To force an update of the config.py simply edit one of the above files and after edits rename it to config.py.  The update will happen the next time sync.sh is run as a cron job or manually by the user.  You can also modify one of the orig, prev or done files and rename to config.py.  Once the update is complete the file will be renamed to config.py.done to indicate update was completed.

Review images to verify that updated images per config.py changes are occuring.  If not then you may have to review the config.py setting to verify there are no typo's or errors that would cause pi-timolo.py to have a runtime error.  In that case fix the problem or restore a known good copy until the issue is resolved.
 








