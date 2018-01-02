How to Manage Settings
* [Editing config.py](https://github.com/pageauc/pi-timolo/wiki/Customize-Configuration#editing-configpy)
* [Tuning config.py Settings](https://github.com/pageauc/pi-timolo/wiki/Customize-Configuration#tuning-configpy-settings)
* [Change config.py using Plugins](https://github.com/pageauc/pi-timolo/wiki/Customize-Configuration#change-configpy-using-plugins)
* [Change config.py Remotely](https://github.com/pageauc/pi-timolo/wiki/Customize-Configuration#change-configpy-remotely)

## Editing config.py

The [***config.py***](https://github.com/pageauc/pi-timolo/blob/master/source/config.py) File stores pi-timolo.py configuration settings.  At run time config.py variables are imported into pi-timolo.py. Use nano editor to customize settings.

    cd ~/pi-timolo.py
    nano config.py

Use nano editor to modify any pi-timolo.py script settings per comments then ***ctrl-x y*** to save changes and exit

## Tuning config.py Settings
The most common config.py settings to change will be flipping or rotating the camera image, Changing camera mode(s) such as motion, timelapse, dashcam, text overlay settings, For more detail see [How to Tune config.py Settings](https://github.com/pageauc/pi-timolo/wiki/Variable-Tuning)

## Change config.py using Plugins
You can also [implement plugins](https://github.com/pageauc/pi-timolo/wiki/How-to-Use-Plugins) to overlay specific variables and override the config.py ones. This allows creating configurations for specific tasks.  There are a number of pre-configured plugins to choose from.  

## Change config.py Remotely
Config.py settings can also be managed from a remote storage service directory that is
[How to Setup config.py for Remote Configuration](https://github.com/pageauc/pi-timolo/wiki/How-to-Setup-config.py-Remote-Configuration)

[How to Run on Boot](https://github.com/pageauc/pi-timolo/wiki/How-to-Run-pi-timolo-on-Boot)
