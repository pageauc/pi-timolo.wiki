makevideo.sh uses avconv to create timelapse videos from images
* [How to Make a Video from Images](https://github.com/pageauc/pi-timolo/wiki/How-to-Make-a-Timelapse-Video-from-Images#how-to-make-a-video-from-images)
* [Edit makevideo.conf Settings](https://github.com/pageauc/pi-timolo/wiki/How-to-Make-a-Timelapse-Video-from-Images#edit-makevideoconf-settings)
* [Copy Archive Video to a Network Share](https://github.com/pageauc/pi-timolo/wiki/How-to-Make-a-Timelapse-Video-from-Images#copy-archive-video-to-a-network-share)
* [How to Automate makevideo.sh](https://github.com/pageauc/pi-timolo/wiki/How-to-Make-a-Timelapse-Video-from-Images#how-to-automate-makevideosh)

## How to Make a Video from Images
This creates a timelapse video from motion or timelapse images. avconv is used to create an mp4 or avi timelapse video from the source jpg files in source folder (default is /home/pi/pi-timolo/timelapse). A temporary working folder is created since avconv requires consecutively numbered filenames.  I often cull small images (very black or very white) so there will be gaps in the numbering.  The soft links created in the working folder are created with consecutive numbering thus eliminating the need for the source folder files to have consecutive numbering.  

## Edit makevideo.conf Settings
Use nano editor to change the makevideo.sh script variables per code comments. 

    cd ~/pi-timolo
    nano makevideo.sh

These are the user settings variables

    # avconv encoding variables for output video
    fps=10               # Output video frames per second
    vid_size='1280x720'  # Output video size width x height
    a_ratio=16:9         # Output video aspect ratio

    # User Settings for source and destination folders
    # Note destination folder will be created if it does not exist
    video_prefix="TL_"
    folder_destination=$DIR/video  # destination folder default $DIR/video (will be created if it does not exist)
    folder_source=$DIR/timelapse   # location of source jpg images for video.  default $DIR/timelapse
    delete_source_files=false      # default false Use with EXTREME CAUTION since true will DELETE source files after    encoding
                                   # If something goes wrong you may end up with no source images and a bad encode.
                                   # delete=true  noAction=false (default)   Note no spaces between variable and value
    share_copy_on=false            # default=false true copies video to the network share via mount location below
    share_destination=$DIR/mnt     # A valid network share mount point to copy video to
                                   # IMPORTANT - Make sure share is mounted or you may get files copied to the folder   

ctrl-x y to save changes

**IMPORTANT** - The variable delete_source_files=true will delete source files (except the most recent) after encoding.  Per code comments use this option with Extreme Caution.   
For Details see GitHub Code here [makevideo.sh](https://github.com/pageauc/pi-timolo/blob/master/source/makevideo.sh)

## Copy Archive Video to a Network Share
To manage local device storage space, makevideo.sh has an option to copy/move the encoded video to a network share mount folder or alternatively a locally attached USB storage device eg thumb drive or external disk.  The specified folder must already exist. If it is a network share in must be mounted with read/write permissions per example below for window share setup with read/write permissions.

    cd ~/pi-timolo
    mkdir mnt
    sudo mount -t cifs -o username=loginname,password=password,uid=pi,gid=pi //serverIP/sharename ./mnt

Add an /etc/fstab entry to connect share at boot time.

See detailed wiki instructions regarding creating network and device mounts here  
* [Mount Network Share](https://github.com/pageauc/pi-timolo/wiki/How-to-Mount-a-Network-Share)
* [Mount USB storage](https://github.com/pageauc/pi-timolo/wiki/How-to-mount-external-storage-drive)

## How to Automate makevideo.sh
You can run makevideo.sh in a crontab

    sudo crontab -e

Then add a crontab entry per example below to run makevideo.sh as pi user every day at 10 pm.  ctrl-x y to exit and save changes

    0 22 * * * su pi -c "/home/pi/pi-timolo/makevideo.sh > /dev/null"
    # Optional start of sync.sh and convid.sh 
    # */5 * * * * su pi -c "/home/pi/pi-timolo/sync.sh > /dev/null"
    # */1 * * * * su pi -c "/home/pi/pi-timolo/convid.sh > /dev/null"

ctrl-x y to exit nano and save changes
   
For Details see Github code here [makevideo.sh](https://github.com/pageauc/pi-timolo/blob/master/source/makevideo.sh)


[How to Convert h264 Video to MP4](https://github.com/pageauc/pi-timolo/wiki/How-to-Convert-h264-video-to-MP4)