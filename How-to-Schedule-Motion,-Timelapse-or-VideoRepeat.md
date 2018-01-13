## Description
   ***pi-timolo.py*** release ***10.x*** now has a schedule start feature that delays starting of a Motion Track, Timelapse or Video Repeat sequence.  This allows customizing the start date and or time for a particular camera operations.  Once the sequence is started (start date/time passed) then pi-timolo.py will continue normally.  If ***startAt*** variable has a date that is in the past then the current date will be substituted and the scheduled time will determine the start operation.

## How to Upgrade
   The default is for ***pi-timolo-install.sh*** to not overwrite configuration files.  If you have upgraded you will have to save your original config.py   
***IMPORTANT:*** pi-timolo.py ver 10.x Adds q Sched Start Feature and 
           Requires latest config.py per commands below

    cd ~/pi-timolo
    cp config.py config.py.bak
    cp config.py.new config.py
    nano config.py    
    
Use nano to Restore Custom Settings from config.py.bak then ctrl-x y to Save and Exit"
## How to Implement
To implement edit ***config.py*** and Add a valid date and/or time to one of the StartAt variables per examples below

    cd ~/pi-timolo
    nano config.py

Use nano editor to customize one or more of the settings.  Note If videoRepeatOn mode is enabled then it overrides Motion Track and Timelapse modes.