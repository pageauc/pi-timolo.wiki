There are several utilities included with pi-timolo

- pi-timolo.sh is a script to launch pi-timolo.py in the background or via entry in /etc/rc.local
- makemovie.sh uses avconv to create mp4 or avi movies from all jpg files in specified folder default (timelapse) see code for details
- makedailymovie.sh uses avconv to create mp4 or avi movies with a unique date/time file name.  
  This is designed to be run from a crontab and is written to work with external share or remote mount. default is local daily_movies
  movie is created in /home/pi/pi-timolo folder and then copied to specified folder_destination that can be local or network.
  see script comments for details and settings.
* sync.sh uses gdrive to push sync local files to a users google drive. see description above for details.
* myip.sh displays active ip addresses of the Raspberry pi (needed if you access webserver.py)
* webserver.py This is a console web server (does not run in background). Execute and access images from another LAN connected computer web browser. Edit the script to set variables like folder path, sort order, web port number (default 8080) Etc. From a console launch the script ./webserver.py then on another computer web browser access the rpi web server 
by entering the RPI's IP address and port.  Eg.  http://192.168.1.123:8080  If you are not sure of your IP address you can use the myip.sh script or raspbian ifconfig command