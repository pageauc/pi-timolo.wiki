### How to sync local files to google drive
gdrive 0.3.8.1 is included with pi-timolo but you can
optionally install gdrive binary from github source see release notes here.
https://github.com/odeke-em/drive/releases. See Download or Compile gdrive from Source
section below for details

Setup gdrive security for secure access to your google drive.
Note: This assumes you have a google drive with a google account eg gmail
and you are using a SSH terminal session logged into your Raspberry Pi computer.
for additional details see https://github.com/odeke-em/drive
From a windows PC that has the Chrome browser installed and logged into your google account eg gmail.

    cd ~
    cd pi-timolo
    gdrive init
    
- command above will display a long url in the RPI SSH session.
- in SSH window use mouse left button to highlight the url (do NOT press enter)
- On the PC Chrome Browser window open a new tab and right click in the top url box
- Make sure you are logged into your google account eg gmail
- Right mouse click in the new tab url box and select paste and go
- This will display a google message to confirm access
- After you Accept a security code box will be displayed
- Use left mouse to highlight security code then right click and copy
- Return to RPI SSH session and right click gdrive init prompt to paste security code
- Press enter to accept code. If OK no errors will be displayed. 
A hidden .gd subfolder will be created in the pi-timolo folder.
.gd contains gdrive security files. For syncing purposes the pi-timolo folder
will be considered as root.

To see the hidden files and folders

    cd ~
    cd pi-timolo
    ls -al

To list gdrive help type gdrive command with no parameters

    gdrive 

To confirm access to your google drive perform the following. 
This should display the contents of your google drive root folder.
either command will work

    gdrive list
    gdrive ls

If you have multiple cameras syncing to google drive
it is advised to change the motion folder name to something unique.  You will
also need to change the config.py motionDir= setting and sync.sh accordingly.
     
Important: Verify the config.py has the motion setting to allow triggering
of the sync.sh process.

    createLockFile = True

The pi-timolo.sync file will then be created when motion images are created.
Check if a pi-timolo.sync file exists in the pi-timolo folder otherwise run

    ./pi-timolo.py
     
and activate motion to create images and a new pi-timolo.sync file.

Run sync.sh script to test google drive syncing with specified local folder
default is /home/pi/pi-timolo/motion. To run sync.sh executed the following

    cd ~/pi-timolo
    ./sync.sh
 
The sync.sh script will perform the following
 
- Verify source and destination folders exists.  Source folder must exist but will create a matching google drive folder if not found.
- Checks if FILES_TO_SYNC= script variable value exists eg *jpg  Exits if no match found.
- Checks if gdrive is already running. Runs gdrive only if it is not already running to avoid spawning multiple instances
- Kills gdrive processes if it has been running too long. default is > 4000 seconds or 67 minutes.
(edit the sync.sh script if you need a different time to kill time period).
- Optionally Looks for a pi-timolo.sync file created by pi-timolo.py indicating there are new files to sync
otherwise it exits without attempting to resolve google drive files with specified local folder.
- Runs a gdrive push to sync local folder with the specified google drive subfolder. Only changed and new files are transferred.
- Reports if gdrive sync was successful or reports errors were encountered 
- Optionally reboots system if script force_reboot=true variable is set and pi-timolo.py is not running. I use this for headless remote operation.
 
### How to Customize Operation of sync.sh 
If you need to sync another folder you will need to edit the sync.sh (ver 1.9) script using nano

    cd ~/pi-timolo
    nano sync.sh

Edit the following variables as required

    SYNC_DIR=motion # folder location of files to sync
    FILES_TO_SYNC='*.jpg' # Set the type of files to sync * for all
    CHECK_FOR_SYNC_FILE=true # true if using pi-timolo sync file otherwise set to false
    SYNC_FILE_PATH=$DIR/pi-timolo.sync # name of pi-timolo sync lock filename
    FORCE_REBOOT=false # true to reboot if pi-timolo not running otherwise set to false

ctr-x y to save changes to sync.sh

* IMPORTANT - ver 1.9 of sync.sh has better error checking.  If a matching remote folder does
not exist it will be created.  Please review bash script code for details. 

Suggest you run sync.sh script from a crontab every 5 minutes or so.  

Add appropriate line to crontab using command

    sudo crontab -e

Add example crontab entry per below then save and exit nano using ctrl-x y

    */5 * * * * /home/pi/pi-timolo/sync.sh >/dev/nul

Note: If sync.sh runs from console but not as a crontab send output to a log file
for diagnosing any issues. eg

    */5 * * * * /home/pi/pi-timolo/sync.sh >/home/pi/pi-timolo/sync.log

Change back to default once issue is found.  Problems can occur if there is
an issue with gdrive.

### Download or Compile gdrive from Source

gdrive 3.8.1 is included with pi-timolo but you can
optionally install gdrive binary from github source see release notes here.
https://github.com/odeke-em/drive/releases. The version included with pi-timolo is a 
renamed version of the drive_armv6 binary.

You can download the official drive_armv6 binary from here

    cd ~
    sudo wget -O gdrive https://github.com/odeke-em/drive/releases/download/v0.3.8/drive_armv6
    # If you are running a Raspberry Pi 3 or B+ with an arm 7 processor you may want to install 
    # arm7 version below by uncommenting
    # wget -O gdrive https://github.com/odeke-em/drive/releases/download/v0.3.8/drive_armv7
    chmod +x gdrive
    sudo cp gdrive /usr/local/bin
    gdrive version
    rm gdrive   # remove temporary downloaded version

* IMPORTANT - If you install drive_arm7 version then timolo-install.sh you will return version back
to drive_arm6 version.  There is no indication on gdrive version that indicates build arm version 

or alternatively compile from source.  I believe it is easier just to use my binary and you can
shasum my gdrive file if you wish.
