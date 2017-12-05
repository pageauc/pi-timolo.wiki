## How to Use Plugins


### DashCam - Takes Continuous series of Videos
**pluginName = dashcam**

You want to take a series of videos like a dash cam.
Manage disk space and delete oldest videos when disk
is close to full or run video session for a set number of minutes.

### Fast Security - Takes Video Stream Image on Motion
**pluginName = secfast**

This plugin will monitor camera view using motion tracking.
When motion tracking is triggered, the camera will save a video stream image
then stop and monitor for the next motion tracking event. This will allow
capture of faster moving objects but lower quality.  The image size will
be smaller so gdrive updates will be quicker.  Note no subfolders are
created and only a limited number of images will be created with
image numbering getting recycled when motionNumMax reached.

This configuration is suitable for a remote security camera or a project
to capture images of faster moving objects.

### Security Camera with Quick Timelapse on Motion
**pluginName = secQTL**

This plugin will monitor camera view using motion tracking.
When motion tracking is triggered, the camera will take a series of 
quick timelapse images to capture motion in HD images.  This may be
more suitable that taking a video and uses less disk space.
Once quick timelapse sequence is complete, motion tracking will resume. 
Note no subfolders are created and only a limited number of images will be created with
image numbering getting recycled when motionNumMax reached.

This configuration is suitable for a remote security camera or a project
to capture HD images of faster moving objects using a timelapse sequence.