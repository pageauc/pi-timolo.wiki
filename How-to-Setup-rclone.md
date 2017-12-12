### Introduction
rclone Allows syncing files from/to many remote storage services
    
### How to Install

    cd ~/pi-timolo
    ./rclone-install.sh install
    
Follow installation instructions after install is complete.
Note Instructions were tested with google drive.

### How to Configure
To configure rclone on RPI

1 Open SSH login session to RPI and execute command below

      rclone config

      Follow rclone prompts. For more Details see  https://rclone.org/
      You will be required to have a login account on the remote service
2 When prompted specify a remote name to idenify remote resource.
      eg gdmedia
3 On RPI, mouse highlight rclone url link (do not hit enter)
  then in logged web browser url bar right click paste and go .
4 On computer web browser security page, Confirm access.
5 Copy web browser access security token and paste into RPI SSH session rclone prompt. Enter to accept
6 To test remote service access. Execute the following where gdmedia is the name you gave your remote service

      rclone ls gdmedia:/

### Example rclone to Google Drive

Example sync 
From RPI Folder media/motion
To remote service name gdmedia: and media/motion folder

    rclone /home/pi/pi-timolo/media/motion gdmedia:media/motion


