## Description
   pi-timolo.py release 10.x now has a schedule start feature that delay starting of a Motion Track, Timelapse or Video Repeat sequence.  This allows customizing the start date and or time for a particular camera operations

## How to Upgrade
   The default is for ***pi-timolo-install.sh***

## How to Implement
To implement edit ***config.py*** and Add a valid date and/or time to one of the StartAt variables per examples below

    cd ~/pi-timolo
    nano config.py

Use nano editor to customize one or more of the settings.  Note If videoRepeatOn mode is enabled then it overrides Motion Track and Timelapse modes.