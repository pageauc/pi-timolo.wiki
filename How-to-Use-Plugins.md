### About Plugins

Plugins configure pi-timolo for special tasks by overlaying
the plugin variables over the current config.py settings.
Plugin Files can be found in the pi-timolo plugins subfolder.
You can customize a particular plugin or create your own.

### How to Enable plugins
To enable pi-timolo plugins perform the following commands From a logged in console or SSH session

    cd ~/pi-timolo
    nano config.py

Edit pluginEnable= variable by setting value to True.  False means plugin option is disabled.

    pluginEnable=True

Then Edit pluginName=  variable to point to a plugin file
in the pi-timolo/plugins subfolder. Example

    pluginName = dashcam

Do Not include .py extension. ctrl-x y to save changes and exit nano editor.

### Description of Available Plugins

#### dashcam - Takes Continuous Series of Videos
This plugin will take a series of videos (default is 120 seconds) like a dash cam.
You can manage disk space and delete oldest videos when disk space
is close to full or run video session for a set number of minutes.


#### secfast - Takes Fast Video Stream Image on Motion
This plugin will monitor camera view using motion tracking.
When motion tracking is triggered, the camera will save a video stream image
then stop and monitor for the next motion tracking event. This will allow
capture of faster moving objects but lower quality. The image size will
be 640x480 based on the stream size. This smaller size is suitable
for gdrive sync updates.  
**Note** - Default is for No creation of subfolders. Also Only a limited number
of images will be created since image numbering is set to recycle when motionNumMax reached.

This configuration is suitable for a remote security camera or a project
to capture images of faster moving objects.

#### secQTL - Security Camera with Quick Timelapse on Motion Track Event
This plugin will monitor camera view using motion tracking.
When motion tracking is triggered, the camera will take a series of 
quick timelapse images to capture motion in HD images.  This may be
more suitable that taking a video and uses less disk space.
Once quick timelapse sequence is complete, motion tracking will resume. 
Note no subfolders are created and only a limited number of images will be created with
image numbering getting recycled when motionNumMax reached.

This configuration is suitable for a remote security camera or a project
to capture HD images of faster moving objects using a timelapse sequence.

### secstill - High Quality Image Taken on Motion Track Event
This plugin will monitor camera view using motion tracking.
When motion tracking is triggered, the camera will take a High Definition (HD) still image
then stop and continue monitoring for the next motion tracking event. There will
be a short delay in taking the image since camera needs time to change from video streaming mode
to still camera mode.  This may cause faster motions to be missed.

This configuration is suitable for a local security camera or a project
to capture high quality images of slower moving objects. 
