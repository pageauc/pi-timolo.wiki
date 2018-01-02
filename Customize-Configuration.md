## Editing config.py

The config.py script allows the use of a number sequence to restrict
the total number of files that need to get sync'd to my google drive
using gdrive.  Currently set to 500 images 
Please note this includes PIL imageFont and imageDraw python modules to
optionally put a date-time stamp on each images.
Make sure you are in the correct folder containing pi-timolo.py

pi-timolo.py reads configuration variables from a config.py file. If
you have different configurations you can keep a template library and
swap new settings in as needed. You can copy cp the required files
to overwrite the existing config.py if required.  Make sure you
save a copy of the config.py if you need to save those settings.

    nano config.py

Use nano editor to modify any pi-timolo.py script settings as required 
eg Threshold, Sensitivity, image prefix, numbering range, etc. 
See [config.py code comments](https://github.com/pageauc/pi-timolo/blob/master/source/config.py) for details.
I have one of my pi-timolo.py camera image settings set to flipped due to the
camera module mounting position in the fake security camera case. 
Review the various config.py settings and edit as desired.
use ctrl-x to save file and exit nano editor.

[How to Tune config.py Settings](https://github.com/pageauc/pi-timolo/wiki/Variable-Tuning)

[How to Setup config.py for Remote Configuration](https://github.com/pageauc/pi-timolo/wiki/How-to-Setup-config.py-Remote-Configuration)

[How to Run on Boot](https://github.com/pageauc/pi-timolo/wiki/How-to-Run-pi-timolo-on-Boot)
