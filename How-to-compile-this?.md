Install python and pip.

Install with pip: (use cmd or PowerShell)
You need at least these:
pyvips
tkinter-tooltip
pillow
pyinstaller

Files: libglib-2.0, libgobject-2.0, libvips-42 and libvips-cpp-42 must be copied from a working copy compiled by the author. These should be located in the same directory as the build.bat file.

Working build can be found in the dist folder.
You must copy a pref.json file where the .exe and libglib... files are. This too, you can get from a working copy of the author. If that doesnt work, try to paste a session .json and a data folder from a working copy.

If you edit any source files, you must delete build and dist folders, otherwise they will have old data.