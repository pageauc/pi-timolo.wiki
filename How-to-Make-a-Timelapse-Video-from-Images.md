### makevideo.sh
This creates a timelapse video from motion or timelapse images. avconv is used to create an mp4 or avi timelapse video from the source jpg files in source folder (default is /home/pi/pi-timolo/timelapse). A temporary working folder is created since avconv requires consecutively numbered filenames.  I often cull small images (very black or very white) so there will be gaps in the numbering.  The soft links created in the working folder are created with consecutive numbering thus eliminating the need for the source folder files to have consecutive numbering.  

Use nano editor to change the makevideo.sh script variables per code comments. 

    cd ~/pi-timolo
    nano makevideo.sh

ctrl-x y to save changes

**IMPORTANT** - There is an option to delete source files after encoding.  Per code comments use this option with Extreme Caution.   
For Details see GitHub Code here [makevideo.sh](https://github.com/pageauc/pi-timolo/blob/master/source/makevideo.sh)

makevideo.sh has an option to copy/move the encoded video to a network share mount folder.  This folder must be mounted with read/write permissions per example below for window share setup with read/write permissions.

    cd ~/pi-timolo
    mkdir mnt
    sudo mount -t cifs -o username=loginname,password=password,uid=pi,gid=pi //serverIP/sharename ./mnt

Add an /etc/fstab entry to connect share at boot time.

See detailed wiki instructions regarding creating network and device mounts here  
* [Mount Network Share](https://github.com/pageauc/pi-timolo/wiki/How-to-Mount-a-Network-Share)
* [Mount USB storage](https://github.com/pageauc/pi-timolo/wiki/How-to-mount-external-storage-drive)

You can run makevideo.sh in a crontab

    crontab -e

Then add an crontab entry per example below to run makevideo.sh as pi user every day at 10 pm.  ctrl-x y to exit and save changes

    0 22 * * * su pi -c "/home/pi/pi-timolo/makevideo.sh >/dev/null"
    
For Details see Github code here [makevideo.sh](https://github.com/pageauc/pi-timolo/blob/master/source/makevideo.sh)
