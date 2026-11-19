### Workflow

* **New Feature:** Ability to view and set machine coordinates
* **New Feature:** Stores a history of work origins and allows for rolling back to a previous one
* **New Feature:** While the job is paused, the Tool Off button can stop the spindle. It will resume automatically
* **New Feature:** A new setting to insert a delay for a few seconds after the spindle starts up
* **Improvement:** Corrected the calculations and improved the safety of the "goto zero" buttons
* **Improvement:** More accurate machine limits, compatible with a variety of homing settings for Grbl, GrblHAL and FluidNC
* **Improvement:** The Pause and Stop buttons remain available until the very end of the job
* **Improvement:** A new setting to hide the controls for the 4th axis if it is supported, but not used
* **Improvement:** The "Recover from line" feature is smarter and more reliable
* **Improvement:** Doesn't reset the "recently homed" status for errors and alerts that don't invalidate the machine position
* **Improvement:** The homing button prevents accidental homing, and has a menu for homing a single axis if the hardware supports it
* **Improvement:** Improved the speed and reliability of the controller detection over USB cable

### User Interface

* **New Feature:** New button to reload the current G-code file or load from a list of recent files
* **Improvement:** Removed the dropdown menu from the Open G-code button to save unnecessary mouse click
* **Improvement:** New dialog for editing all application settings in one place
* **Improvement:** Allow clearing the key assignment in the keyboard shortcut editor
* **Improvement:** The keyboard shortcuts are listed in the button tooltips to make them more discoverable
* **Improvement:** New settings to disable the autostart and the tray icon, making it behave like a regular desktop app
* **Improvement:** Windows installer setting to control the file associations for G-code file types
* **Improvement:** The dialogs for opening files remember their directory, with separate settings for G-code, macros and Grbl settings
* **Improvement:** The position of the main window is preserved between runs
* **Improvement:** Improved readability for Light and Dark themes
* **Bug Fix:** Fix for dragging sliders with the mouse to their min and max position

### 3D View

* **New Feature:** Added playback controls to the simulation and fixed many bugs
* **Improvement:** Options to hide view elements like the grid, ruler, tool marker, and more
* **Improvement:** Optimized memory usage to allow for loading of larger files
* **Improvement:** Option to rotate the view with the left or middle mouse button
* **Bug Fix:** Updated the 3D view to properly show arcs in the XZ and YZ planes
* **Bug Fix:** Fixed the orbiting controls rotation axis
* **Bug Fix:** Fixed the wrong bounding box for the machine area
* **Bug Fix:** Fixed the grid alignment and sizing
* **Bug Fix:** Fixed GPU memory leaks

### Grbl Settings Editor

* **Improvement:** Added a new option to view only the modified settings, and buttons to revert each change
* **Improvement:** Added more known GrblHAL settings and updated wrong descriptions
* **Improvement:** Added support for a 4th axis in settings $3 and $23
* **Improvement:** The step calculation wizards handle wider selection of hardware and now support the 4th axis setting $103
* **Improvement:** Basic support for FluidNC that shows the configuration file
* **Improvement:** The presets and flashing tools for OpenBuilds hardware have been removed, since it is no longer in production
* **Bug Fix:** Fixed a bug where using the search filter loses all unsaved changes
* **Bug Fix:** Fixed the broken tooltips for the setting descriptions
* **Bug Fix:** Fixed bugs in the backup feature that would corrupt certain settings, especially for GrblHAL

### Surfacing Wizard

* **Improvement:** New option to extend the surfaced area by the tool radius
* **Bug Fix:** Fix for a bug where the last row was sometimes skipped

### Macro Management

* **New Feature:** Added ability to organize macros into groups
* **Improvement:** Added ability to back up all macros to a single file
* **Improvement:** Added ability to create a new macro from existing G-code or JavaScript file
* **Improvement:** Added ability to automatically reload JavaScript macros from external files in development mode
* **Improvement:** Enabled security isolation measures to prevent scripts from accessing the operating system
* **Improvement:** A new 'safe mode' switch to disable auto-start macros

### **New Feature:** Heightmap Tool

* You can generate a heightmap by sampling the surface at multiple points
* The heightmap can then be used to modify the G-code to follow the surface

### Code Improvements

Last but not least, there have been countless improvements to the codebase behind the scenes.
The goal is to improve the readability and maintainability for long-term development.

* Removal of dead, redundant or duplicated code
* Simplification of convoluted logic with better handling of edge cases and race conditions
* Use of safer language practices like strict mode, scoped variables, ECMAScript modules
* Static code analysis using ESLint
* Upgrade to the latest Electron framework