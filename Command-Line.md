The Groove Control exe has a few useful command line parameters

**\<file path\>** (needs to be the first parameter). Specify a G-code file to open. If Groove Control is already running, the file will be opened in the existing window

**-showGui** - forces the main window to open. This is useful if Groove Control starts minimized to the taskbar tray

**-resetSize** - use this to clear the stored window size and position. This is useful in case the window appears in the wrong place, like for example on an old monitor that is no longer connected

**-safeMode** - disables the startup JavaScript macros. Use this if a macro is causing trouble on startup

**-devMode** - Use when developing JavaScript macros. It does 2 things

1. Allows JavaScript macros to use the node.js features like file system access and other modules. This lets you develop more powerful scripts, however it may also give malicious or buggy scripts access to the PC
2. If a JavaScript macro starts with the line **// LOAD: \<file path\>**, then the contents of the macro will be loaded from that file on startup, and every time the macro is edited. This allows the script to be edited in a text editor instead of the tiny script text box. Remove the first line when you are done with development

Dev mode can be permanently enabled from the [config.json](config.json-file) file.

**-debug** - opens the browser development tools on startup (equivalent to pressing Ctrl+Shift+I)
