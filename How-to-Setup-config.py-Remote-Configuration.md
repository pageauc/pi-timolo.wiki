## How to Remotely Manage Configuration Files

### How to Implement
***NOTE:*** Changes below can be done using menubox.sh WATCH menu pick

* Edit watch-app.sh variable ***watch_config_on=true***   
* Edit ***rclone_name=*** variable for a previously [setup rclone remote storage service name](https://github.com/pageauc/pi-timolo/wiki/How-to-Setup-rclone)   
* Optionally Edit ***sync_dir=*** and/or ***sync_list=*** variables  
* Run ***./watch-app.sh*** and the local and remote sync folders will be created with ***.done and .orig*** file extensions for each file in the ***sync_list*** variable list   
* Configure a crontab entry to run ***watch-app.sh*** per your schedule needs eg every 10 minutes per Example crontab entry below using ***sudo crontab -e*** command   

Entry below will run watch-app.sh every 10 minutes as pi user

    */10 * * * * si pi -c "/home/pi/pi-timolo/watch-app.sh  > /dev/nul"

### How to Manage pi-timolo Files from the Remote Storage Service folder
***watch-app.sh*** allows editing config.py and other allowed pi-timolo files per ***sync_list*** variable on a remote storage service folder per ***sync_dir*** variable.  A sync subfolder per variable ***sync_dir*** is automatically created on the local pi-timolo folder and remote storage service root if they do not exist. Files are given extensions ***.done, .orig and .prev*** . To implement a change remove the extension from one of the files (normally ***.done***). 

The changed file(s) will be sync'd to the remote RPI sync per a scheduled crontab entry on the RPI.  The changes will then be copied to the pi-timolo folder and pi-timolo.py restarted.  If the change fails and pi-timolo does not restart successfully, the changes will be rolled back and the files will have ***.err*** extension.  If successful the files will return with a ***.done*** extension to indicate change was successful. A ***.prev*** version will be the previous version before the last change attempt.  ***.orig*** will be a backup copy of the original working file when the the sync folder was created (unless later modified locally on the RPI or a new local sync folder is created). 

Changed config.py or other allowed files can be modified and uploaded to the remote watch_app.sh subfolder per ***sync_dir*** variable.  You can also modify them directly on the remote storage service (eg google drive notepad).  You can do this by temporarily renaming file with a ***.txt*** extension eg config.py.done.txt edit the file then rename it to config.py and the change will be synced per next crontab schedule.  If successful, file will be returned with ***.done*** and previous (un modified version) with .prev extension. If change failed (pi-timolo.py did not restart successfully) then file(s) will have ***.err*** extension.

If you delete the local or remote folder specified by ***sync_dir*** variable it will automatically be recreated the next time watch-app.sh is run manually or via crontab entry.  This can be useful if you intentionally or unintentionally delete the local or remove folder.  It can also be handy for refreshing files.

### Prerequisites
Before doing the steps in this wiki section, make sure that you have successfully [Configured a remote storage service using rclone](https://github.com/pageauc/pi-timolo/wiki/How-to-Setup-rclone#how-to-configure-a-remote-storage-service)
 
* [How To Setup rclone Sync](https://github.com/pageauc/pi-timolo/wiki/How-to-Setup-rclone#how-to-configure-a-remote-storage-service)
* [How to Automate rclone with watch-app.sh](https://github.com/pageauc/pi-timolo/wiki/How-to-Setup-rclone#how-to-automate-rclone)

### Edit watch-app.sh Variables
watch-app.sh can remotely manage config.py and other variable settings file for pi-timolo.py via rclone and your selected remote storage service.  This allows changing config.py and other designated files from a folder on a remote storage service eg google drive.  This is useful if you have a camera that is in a remote location.  ***Note*** the camera Must have an internet connection for this to work.

***IMPORTANT*** You can also manage watch-app.sh settings using ***./menubox.sh***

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
 
***Note*** You can specify a unique identifier for ***sync_dir***. This allows managing multiple configurations eg I call one of mine tx-deck-conf-sync.  This folder will automatically be created locally using copies of files specified in ***sync_files*** list.  One copy will have a .done and another with .orig extension.  These will initially be identical. the folder specified by sync_dir will then be synced to the specified remote storage drive root folder and will have the same name and contents.  You can leave the ***sync_files*** list as default unless you want to be able to remotely edit other pi-timolo files.

To Run watch-app.sh execute the following commands

    cd ~/pi-timolo
    ./watch-app.sh

This will run watch-app.sh and perform the following if watch_app_on=true
* If a local folder in ~/pi-timolo per ***sync_dir*** variable does not exist then watch-app.sh will create one.
* rclone will then sync the local folder to a remote folder of the same name on the remote storage drive folder. It will be created if it does not already exist.  
* A copy of the config.py called config.py.orig and config.py.done will be saved into the ***sync_dir*** variable folder name created above.  All files in the ***sync_files*** variable will also have .orig and .done extensions.  
* If watch-app.sh was successful in doing the above, then a local copy of the ***sync_dir*** variable folder will be created and a config.py.prev will be created into the local folder.
* watch-app.sh will then check for a remote config.py file in the remote storage drive sync_dir variable folder
* If remote config.py is found then a copy of the local config.py will be created called config.prev.
* rclone will then copy the remote config.py down and overwrite the original ~/pi-timolo/config.py
* If the config.py replacement was successful then the remote config.py will be renamed config.done.  This will indicate to the user that the update was done successfully.  If pi-timolo.py did not successfully restart then changes will be undone and the returned file will have a .err extension.
* The sync_dir variable folder will then be synced with the associated remote storage drive folder
* pi-timolo will then be restarted or rebooted depending on the FORCE_REBOOT variable setting.

### How to Remotely Update config.py 
There will be a config.orig on the google drive.  This will be the original config.py that was made when the folder was created.  There will also be a config.py.prev that is a copy of the last changes made to config.py.  The config.done will be the last config.py update.  To force an update of the config.py simply edit one of the above files and after edits rename it to config.py.  The update will happen the next time sync.sh is run as a cron job or manually by the user.  You can also modify one of the orig, prev or done files and rename to config.py.  Once the update is complete the file will be renamed to config.py.done to indicate update was completed.

Review images to verify that updated images per config.py changes are occuring.  If not then you may have to review the config.py setting to verify there are no typo's or errors that would cause pi-timolo.py to have a runtime error.  In that case fix the problem or restore a known good copy until the issue is resolved.
 








