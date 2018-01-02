How to Manage Settings
* [Editing config.py](https://github.com/pageauc/pi-timolo/wiki/Customize-Configuration#editing-configpy)
* [Tuning config.py Settings](https://github.com/pageauc/pi-timolo/wiki/Customize-Configuration#tuning-configpy-settings)
* [Change config.py using Plugins](https://github.com/pageauc/pi-timolo/wiki/Customize-Configuration#change-configpy-using-plugins)
* [Change config.py Remotely](https://github.com/pageauc/pi-timolo/wiki/Customize-Configuration#change-configpy-remotely)

## Editing config.py

The [***config.py***](https://github.com/pageauc/pi-timolo/blob/master/source/config.py) File stores pi-timolo.py configuration settings.  At run time config.py variables are imported into pi-timolo.py. Use nano editor to customize settings.

    cd ~/pi-timolo.py
    nano config.py

Use nano editor to modify any pi-timolo.py script settings [per comments](https://github.com/pageauc/pi-timolo/blob/master/source/config.py) then ***ctrl-x y*** to save changes and exit.

If settings get really messed up and you want to return to a stock configuration you can rename or delete the existing config.py and run ***./pi-timolo.py*** and a new version will automatically be downloaded if there is an internet connection. You can also download a new config.py manually per commands below.

    cd ~/pi-timolo
    cp config.py config.py.bak
    wget -O config.py https://raw.github.com/pageauc/pi-timolo/master/source/config.py

This will download a new copy of config.py from the GitHub repo.

## Tuning config.py Settings
The most common config.py settings to change will be flipping or rotating the camera image, Changing camera mode(s) such as motion, timelapse, dashcam, text overlay settings, For more detail see [How to Tune config.py Settings](https://github.com/pageauc/pi-timolo/wiki/Variable-Tuning)

## Change config.py using Plugins
You can also [implement plugins](https://github.com/pageauc/pi-timolo/wiki/How-to-Use-Plugins) to overlay specific variables and override the config.py ones. This allows creating configurations for specific tasks.  There are a number of pre-configured plugins to choose from.  

## Change config.py Remotely
Config.py settings can also be managed from a remote storage service directory that is
[How to Setup config.py for Remote Configuration](https://github.com/pageauc/pi-timolo/wiki/How-to-Setup-config.py-Remote-Configuration)

[How to Run on Boot](https://github.com/pageauc/pi-timolo/wiki/How-to-Run-pi-timolo-on-Boot)
