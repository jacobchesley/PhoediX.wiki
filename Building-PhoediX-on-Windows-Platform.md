## Download and install wxWidgets, LibRaw, and LibTIFF source repositories.

* https://www.wxwidgets.org/downloads/
* https://www.libraw.org/download
* http://www.simplesystems.org/libtiff/

## Modify LibRaw Makefile to statically link with VS Runtime
This will prevent the need to distribute VS runtime with PhoediX.

* In file Makefile.msvc, change flag "/MD" to "/MT" in COPT variable definition

## Modify LibTiff Makefile to statically link with VS Runtime
This will prevent the need to distribute VS runtime with PhoediX.

* In file nmake.opt change flag "/MD" to "/MT", and flag "MDd" to "MTd" in Compiler related options section.

## Add libraries to Window System Environment Variables:
(example directories)
* wxWidgets | C:\Development\wxWidgets-3.1.2
* Libraw | C:\Development\LibRaw-0.19.5
* Libtiff | C:\Development\tiff-4.0.10

## Build Libraries
Run the following bat files (located in Phoedix/Setup/Windows/) after compile flags are set for LibRaw, and LibTIFF, and envrionment variables are added:
* SetupLibraw
* SetupLibtiff
* SetupwxWidgets

## Build PhoediX
* Build directly in Visual Studio OR...</br>

If building from Makefile, modify Makefile_win64 (top three lines) and set Library Locations for:<br/>(example directories)
* WX_PATH = C:\Development\wxWidgets-3.1.2
* LIBRAW_PATH = C:\Development\LibRaw-0.19.5
* LIBTIFF_PATH = C:\Development\tiff-4.0.10

Run nmake -f Makefile_win64 in VS Command Line Tools set for x64 Architecture. 

