Install python and pip.

Install with pip: 

pyvips
tkinter-tooltip
pillow
pyinstaller


Needed Files (for building): libglib-2.0, libgobject-2.0, libvips-42 and libvips-cpp-42 must be copied from a working copy compiled by the og author. These should be located in the same directory as the build.bat file.

Working build can be found in the dist folder.
A prefs.json must be present in the same folder as the .exe. This should be automatically copied to .dist, but there is another copy in the source folder.

If you edit any source files, you must delete build and dist folders, otherwise they will have old data.
