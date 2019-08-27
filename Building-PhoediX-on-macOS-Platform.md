## Download and install wxWidgets, LibRaw, and LibTIFF source repositories.

* https://www.wxwidgets.org/downloads/
* https://www.libraw.org/download
* http://www.simplesystems.org/libtiff/

## Create build folder in PhoediX
Create a new directory in PhoediX project named "build"

## Build Libraries
Modify then run the following sh files (located in Phoedix/Setup/macOS/).  Modify each to cd to correct directory, then run.
* SetupPhoediX
* SetupLibraw
* SetupLibtiff
* SetupwxWidgets

## Build PhoediX
Run make -f Makefile_macOS_64 
