The file is stored in the user settings directory for Groove Control. For Windows the file is located in **%APPDATA%\\GrooveControl**. For Linux it is in **Home/.config/GrooveControl**.

The file is used to store user preferences that are generated at runtime (e.g. the file history, tray icon settings, etc), as well as some parameters that are not editable by the program. They can only be changed by editing the file.

**persistDisplayMode** - set to *true* to also remember the program’s maximized state in addition to the window position and size

**forceDevMode** - set to *true* to permanently enable **devMode**. This is useful if you have macros that require extended functionality. Beware that this also gives access to your PC to every macro that you run. Only enable it if you trust the scripts you have installed

**grblWaitResponse** - how long to wait for a response during initial handshake with the controller. The default is 1 second. Increase it if your controller is slow to respond

**grblWaitReboot** - *(only for USB connection, not for WiFi)* if the first attempt to contact the controller fails, the software will send a reboot signal and wait for a period of time before attempting to communicate. The default is 2 seconds, which seems to be enough for most controllers to reboot. Some may need extra time – for example to initialize the networking or other subsystems
