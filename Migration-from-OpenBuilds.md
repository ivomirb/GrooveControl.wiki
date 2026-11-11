Groove Control is simply an upgrade for the original OpenBuilds software. However since it is a different application, the settings will not automatically transfer from one to the other. You will have to migrate them manually.

### Macros
If you have a large number of existing macros, you can use the [Macro Manager plugin](https://github.com/ivomirb/GrooveControl/blob/master/UsefulMacros/MacroManager.js) to export all macros from OpenBuilds to a json file and then import them into Groove Control.

You should do this before adding any macros to Groove Control, since the import process is going to replace them with the contents of the file.

> Note: The exported file will have the Macro Manager plugin inside it since it was present during the export. After importing into Groove Control, you will need to remove it.

Alternatively, you can export and import select macros one by one.

> Note: The vast majority of the JavaScript macros are expected to be compatible. Groove Control attempts to preserve the internal details as much as possible for backwards compatibility. In rare cases a script may break due to some implementation change. Most often it should be an easy fix. Contact me for assistance if you are having trouble.

### Keyboard Shortcuts
If you use keyboard shortcuts, you will have to enable them in the Groove Control settings. They are disabled by default for safety.

The default key assignments match the ones from OpenBuilds. If you have modified them, you will have to make your edits again.
> Note: Groove Control allows you to clear the shortcut for each action. Consider removing the ones you don't need to avoid accidental activation.

### Probe Settings
You will have to configure the probe settings again. This includes the probe type, probe thickness, and the endmill diameter used for XY probing.

### Diagnostic Settings
OpenBuilds has a number of settings to disable certain features, like the 3d view, console, or DRO updates.

Groove Control removes most of them since they don't contribute much to performance, especially on modern hardware.

You can still disable the 3d view from the central Settings dialog.