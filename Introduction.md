About PI-TIMOLO [![Mentioned in Awesome <INSERT LIST NAME>](https://awesome.re/mentioned-badge.svg)](https://github.com/thibmaek/awesome-raspberry-pi)
* [Program Description](https://github.com/pageauc/pi-timolo/wiki/Introduction#program-description)
* [Program Features](https://github.com/pageauc/pi-timolo/wiki/Introduction#program-features)
* [File Management](https://github.com/pageauc/pi-timolo/wiki/Introduction#file-management)
* [Background History](https://github.com/pageauc/pi-timolo/wiki/Introduction#background-history)
* [Alternative Security Camera Solutions](https://github.com/pageauc/pi-timolo/wiki/Introduction#alternative-security-camera-solutions)

## Program Description
***pi-timolo.py*** is a python picamara module application for a Raspberry PI computer. A RPI camera
module must be attached. It is designed for Long Duration Night (lowlight) Time Lapse and/or Motion Detection.  Twilight transitions are auto detected based on a camera light threshold setting, so a clock is not required. Customization settings are saved in the [***config.py***](https://github.com/pageauc/pi-timolo/blob/master/source/config.py) file.

I mainly use pi-timolo for local and remote (3000 km away) headless security cameras and managing configuration and media uploads to an rclone remote storage service names This avoids having to use a 3rd party connection solutions since my remote camera(s) are on a private RV park network where SSH and other solutions won't work. I also [***sync images and Media Files***](https://github.com/pageauc/pi-timolo/wiki/How-to-Setup-rclone) to my google drive using rclone that can access many remote storage services. It is also handy for timelapse and web cam tasks.  There are plugins to overlay specialized usage tasks over the config.py settings.
Image file names can be saved by Number Sequence or Date/Time Naming.  Time Lapse and Motion
image files can be named and saved to different folders or the same folder if desired since there is an
optional prefix setting for each.
 
***NOTE:*** PI-TIMOLO uses low light long exposure for night motion and/or time lapse images.
The program can detect motion during low light, although the long exposure times
can cause blurring of moving objects.

This application uses the picamera python module and a recent Raspberry PI Raspbian
firmware and updates to work properly.
Here are some motion and time lapse [YouTube Videos](https://www.youtube.com/playlist?list=PLLXJw_uJtQLa11A4qjVpn2D2T0pgfaSG0)

## Program Features

* Easy Installation using run [pi-timolo-install.sh](https://github.com/pageauc/pi-timolo/blob/master/source/pi-timolo-install.sh) by cutting and pasting a curl command to [install/upgrade of pi-timolo](https://github.com/pageauc/pi-timolo/wiki/How-to-Install-or-Upgrade) code and dependencies.
* Can run on single core RPI's including early Raspbian versions like Wheezy. If using the opencv motion tracking mode, a quad core processor will improve performance.
* Release 12.0 Added Panoramic Image stitching using Pimoroni or Waveshare (or compatible) pantilthat hardware. Image Stitching uses a modifed
version of [OpenPan](https://github.com/pageauc/OpenPano) that is modified to accept Output file path as the first parameter.
* pi-timolo.py can run Time lapse, Motion tracking and Pano together or separately plus other video features like video repeat (dashcam mode) and motion quick timelapse.
* Night Timelapse and Motion images use low light long exposure
* [pi-timolo.py](https://github.com/pageauc/pi-timolo/blob/master/source/pi-timolo.py) auto detects day, night and twilight changes without using a clock. This is useful if the RPI reboots without an internet connection or network ntp (time) server.
* Image date/time and name can be put directly on images. Position and color can be specified. Option to flip color between night and day to allow for better visibility.
* Allows logging of summary data to a file or detailed verbose data when enabled 
* [Configuration variables](https://github.com/pageauc/pi-timolo/wiki/Customize-Configuration) are saved in a config.py or video.conf files. This allows pi-timolo.py to be updated without having to redo variable values. This also allows swapping in different saved configurations.
* Has a number of [plugins](https://github.com/pageauc/pi-timolo/wiki/How-to-Use-Plugins) for specialized tasks that can overlay config.py settings and leave config.py unchanged.  There are a variety of plugs for specialized tasks included or you can create your own.
* Optional [Schedule Start](https://github.com/pageauc/pi-timolo/wiki/How-to-Schedule-Motion,-Timelapse-or-VideoRepeat) Feature for motion, timelapse or video repeat modes. Allows delaying these modes to a future date and or time. Note: Disabled in Raspbian Wheezy due to python-dateutil pip ssl install [security issue](https://github.com/pypa/pip/issues/4817).
* [menubox.sh](https://github.com/pageauc/pi-timolo/wiki/How-To-Run-menubox.sh) admin menuing system makes it easier to manage and run program features
* Includes a standalone customizable [web server](https://github.com/pageauc/pi-timolo/wiki/Access-images-via-webserver) for viewing media files from another LAN connected computer via web browser.
* watch-app.sh allows [remotely managing](https://github.com/pageauc/pi-timolo/wiki/How-to-Setup-config.py-Remote-Configuration) pi-timolo.py [config.py settings over the internet](https://github.com/pageauc/pi-timolo/wiki/How-to-Setup-config.py-Remote-Configuration) restart, reboot, running admin script, Etc using rclone sync folder on a remote storage service of your choice.  
* Includes Rclone and sync scripts to [sync media files to a remote storage service](https://github.com/pageauc/pi-timolo/wiki/How-to-Setup-rclone) like google drive, drop box, Etc. You can then remotely view media files from internet devices/computers via remote storage service web page interface or computer/android/IOS service Apps. I use google drive and dropbox and view from their secure web interface. You can also share links to media files if desired. 
* Includes a [one file webserver.py](https://github.com/pageauc/pi-timolo/wiki/Access-images-via-webserver) to dynamically view files (images/videos) from a network computer web browser.
* Option to use threaded video streaming for opencv motion tracking detection that avoids most false positive events.  Threading also speeds image frame rate.  
* Option to take save a fast video frame image rather than a still image that would take time.  
* Option for creating DateTime named motion and/or timelapse subfolders with new folder creation triggered by MaxFiles or MaxHours settings.  These settings are in [config.py](https://github.com/pageauc/pi-timolo/blob/master/source/config.py)
* Option for maintaining a specified number of the most recent files in separate motion or timelapse recent folders
* Option to manage disk space by deleting older files in specific folder tree with specified extensions.  A free space setting is used as trigger for deletion of oldest files in the specified folder tree.
* Includes makevideo.sh script to help [create timelapse mp4 or avi videos from images](https://github.com/pageauc/pi-timolo/wiki/How-to-Make-a-Timelapse-Video-from-Images).
* Includes convid.sh script [converts h264 videos to mp4 format](https://github.com/pageauc/pi-timolo/wiki/Utilities) and allows viewing videos from [local webserver](https://github.com/pageauc/pi-timolo/wiki/Access-images-via-webserver) or [remote storage service if sync'd](https://github.com/pageauc/pi-timolo/wiki/How-to-Setup-rclone)
* Includes [mvleavelast.sh](https://github.com/pageauc/pi-timolo/blob/master/source/mvleavelast.sh) script to move all but last file (since may still be active)
  This allows files to be moved to a folder mount point on a remote share if required.
 
See [wiki main page](https://github.com/pageauc/pi-timolo/wiki) or wiki side bar menu for details on these features and more

## File Management
### Filezilla
For managing or transferring files from an external windows or other network computer a good choice is [***filezilla***](https://filezilla-project.org/). This allows transferring files using SFTP protocol.  I use this quite a bit for development and transferring media files to my PC or NAS 
### Midnight Commander
For local RPI File management, I like to use [***Midnight Commander***](https://linode.com/docs/tools-reference/tools/how-to-install-midnight-commander/), although filezilla can also do some local file management tasks.  This runs in an SSH console session and can use a mouse.  This makes managing folders and directories easier.  To install mc (Midnight Commander).  From a console session

    sudo apt-get -y install mc
    mc

use the function keys for bottom options and/or mouse for selecting files and top/bottom menu options.  type exit or press F10 key to exit.
  
## Background History
I have been working on a headless internet capable security camera using two types of
security camera cases. One is a small fake plastic security cam case
from Amazon.  Model A or B fits inside with wifi only.

http://www.amazon.com/gp/product/B004D8NZ52/ref=oh_details_o01_s00_i00?ie=UTF8&psc=1

Here is a larger aluminum camera case that I have a model B installed in.  
This one has room for a usb power supply etc.

http://www.amazon.com/Monoprice-108431-Outdoor-Camera-Switchable/dp/B007VDTTTM/ref=sr_1_72?ie=UTF8&qid=1393884556&sr=8-72&keywords=fake+security+camera

After some work I now have the Raspberry Pi security camera's working
efficiently from a software point of view. The current configuration uses
the pi-timolo.py script to save files to a number sequence or a date-time
sequence. I also added some code to optionally put date/time information
directly on the photo images. This is convenient to see the exact time stamp
that the photo was taken. 
Using number sequencing allows limiting the number of files that need to
get synchronized to my google drive. 
It was too much to manage all the dated files and clean up google drive.  
This method restricts the number of motion files that need to get updated
via the sync.sh. It is suggested you set up a crontab for sync.sh script.
  
The pi-timolo.tar file is a complete setup including instructions.
To automate the camera operation, I have setup pi-timolo.py to run from
a /etc/init.d/pi-timolo.sh bash script by copying /etc/init.d/skeleton file
to pi-timolo.sh script (sample included).

## Alternative Security Camera Solutions
If you are looking for a good web based RPI camera interactive interface, I would
highly recommend application links below.  They are relatively easy to install
and work well. But I still prefer pi-timolo for remote headless camera situations since I can
upload to my google drive and run timelapse and motion simultaneously. 

### Speed Camera with plugin
The GitHub [Speed Camera](https://github.com/pageauc/speed-camera) project can be used as a motion tracking security camera. It will run using a webcam under windows, Mac, Unix operating systems as well as Raspberry pi using webcam or picamera module. It is suggested you configure plugins and use secwebcam480.py or secpicam480.py plugin. webserver.py can be used to view files on local LAN. rclone can be configured to upload security images to a remote storage service of your choice so you can view files from an internet connected computer or IOS, Android device using a web browser or device remote service application Eg Google Drive, DropBox, App Etc.  See [Wiki for Details](https://github.com/pageauc/speed-camera/wiki) 

### RPI-Cam-Web-Interface
The web interface below can sometimes be a little finicky and do not allow
concurrent motion and time lapse as far as I can tell. for more details see [RPI-Cam-Web-Interface](http://elinux.org/RPi-Cam-Web-Interface)
### MotionPie
MotionPie is run from a customized SD card image. For more details see 
[MotionPie Wiki](https://github.com/ccrisan/motionPie/wiki) and [MotionPie github repo](https://github.com/ccrisan/motionpie)  

