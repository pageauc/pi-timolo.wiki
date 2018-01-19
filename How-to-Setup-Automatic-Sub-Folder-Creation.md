Configure settings to auto create subfolders when specific condition is reached.
* [Introduction](https://github.com/pageauc/pi-timolo/wiki/How-to-Setup-Automatic-Sub-Folder-Creation#introduction)
* [Automatically Create SubFolders](https://github.com/pageauc/pi-timolo/wiki/How-to-Setup-Automatic-Sub-Folder-Creation#automatically-create-subfolders)
* [Test Changes](https://github.com/pageauc/pi-timolo/wiki/How-to-Setup-Automatic-Sub-Folder-Creation#test-changes)

## Introduction
[***config.py***](https://github.com/pageauc/pi-timolo/blob/master/source/config.py) has settings for automatically creating subfolders based on time or maximum number of files in a subfolder.  subfolders are created and named by date-time.  This can be very useful when dealing with a long timelapse, motion track or video repeat sequence.

## Automatically Create Subfolders
Edit config.py using [menubox.sh](https://github.com/pageauc/pi-timolo/wiki/How-To-Run-menubox.sh) SETTINGS menu.

    cd ~/pi-timolo
    ./menubox.sh

or edit directly with nano

   nano config.py

Select the section(s) (motion track, timelapse or video repeat) you want to have sub folders.  Review the settings  Below is a typical configuration that creates timelapse images based on maximum files in a subfolder. 

    timelapseNumRecycle = False  # default= True Restart Numbering at NumStart  False= Surpress Timelapse at NumMax
    timelapseNumStart = 100000  # default= 1000 Start of timelapse number sequence
    timelapseNumMax = 0         # default= 2000 Max number of timelapse images desired. 0=Continuous
    timelapseExitSec = 0        # default= 0 seconds Surpress Timelapse after specified Seconds  0=Continuous
    timelapseSubDirMaxFiles = 10000 # 0=off or specify MaxFiles - Creates New dated sub-folder if MaxFiles exceeded
    timelapseSubDirMaxHours = 0 # 0=off or specify MaxHours - Creates New dated sub-folder if MaxHours exceeded

This will run a continuous timelapse sequence starting at the image number sequence at 100000.  No Exist by max number or elapsed seconds is set.  A new date/time named timelapse subfolder will be created when there are ten thousand files in the folder.  You will need to ensure there is sufficient disk space (external storage drive is recommended)

There are similar settings for motion and video repeat.

## Test Changes
To Test changes ensure ***verbose*** = ***True*** in config.py stop and restart pi-timolo.py using ***menubox.sh*** or from console using commands below. 

    cd ~/pi-timolo
    ./pi-timolo.sh stop
    ./pi-timolo.py

If everything runs OK and a subfolder is created then you can set ***verbose*** = ***False*** and restart pi-timolo as a background task.  Note you may want to restart the image name number sequences by deleting ***.dat*** files.  When the number of files in a subfolder reaches the timelapseSubDirMaxFiles setting then a new date/time stamped subfolder will be created.  You may restart pi-timolo.py at any time without affecting the current subfolder since it will continue to be used until the trigger condition is reached (max files or max seconds).


