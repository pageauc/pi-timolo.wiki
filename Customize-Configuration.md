### Editing config.py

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
See config.py code comments for details.
I have one of my pi-timolo.py camera image settings set to flipped due to the
camera module mounting position in the fake security camera case. 
Review the various config.py settings and edit as desired.
use ctrl-x to save file and exit nano editor.

### Disable Camera LED

To disable the red LED you simply need to add the following line to your config.txt file :

    disable_camera_led=1

To edit the config.txt file you can use Nano :

    sudo nano /boot/config.txt


### Image Quality Settings

The default config.py motion track setting is

    motionTrackQuickPic=True 

that uses a stream image since it is much faster. If you want better quality motion images, then set

    motionTrackQuickPic=False 
 
This will stop the motion track stream and save a pi-camera image. There will be a several second delay for the pi-camera to switch between stream mode and image mode. This will take a much better image.

Note You can also adjust default jpg image quality using the config.py image setting

    imageJpegQuality = 20      # default = 20  Valid jpg encoder quality values 1(high) - 40(low)

20 is the default camera quality and should be OK.

Please Note: The original pi-timolo.py was converted to use opencv motion tracking instead of motion detection since it greatly reduces false positives and also allows capturing a quickpic frame image from the motion track stream.

[How to Setup config.py for Remote Configuration](https://github.com/pageauc/pi-timolo/wiki/How-to-Setup-config.py-Remote-Configuration)

[How to Tune config.py Settings](https://github.com/pageauc/pi-timolo/wiki/Variable-Tuning)

[How to Run on Boot](https://github.com/pageauc/pi-timolo/wiki/How-to-Run-pi-timolo-on-Boot)
