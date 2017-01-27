# DRAFT

Note: This guide assumes you will use Qt Creator to build and install anything involving CMake, including Phoenix and its CMake-compatable dependencies.

### Dependencies
- Windows Vista x64 or better (we develop on Windows 10 Anniversary)
- [Microsoft Visual Studio Community Edition 2015](https://www.visualstudio.com/en-us/downloads/download-visual-studio-vs.aspx) (or better)
- [CMake 3.6.0](https://cmake.org/download/)
  - Add to PATH only if you do not have other versions of CMake on your system (such as MSYS2)
  - 3.6.1 and 3.6.2 will not compile correctly due to a bug
    - Edit the download link manually
- [GStreamer 1.8.x](https://gstreamer.freedesktop.org/data/pkg/windows/)
  - Always custom install to `C:\gstreamer` (it will choose the drive with the most free space by default)
- [pkg-config-lite](https://sourceforge.net/projects/pkgconfiglite/files/)
  - Install to a location in your PATH, I personally create a `bin` folder in my home folder and add that to PATH: `C:\Users\athairus\Documents\bin\...`
- Qt 5.7 (install MSVC version)
- Qt Creator
- SDL2
- zlib
- libsamplerate ([MEGA](https://mega.nz/#!4d4TlLra!1_sjbeJHWy8A7vGmvipZyA3YIG30RvFeVgVPGlE6Rz8) | [Dropbox](https://dl.dropboxusercontent.com/u/6484779/libsamplerate-0.1.8.7z))

### Create a prefix
Make a folder somewhere that will hold your compiled libraries and header files. For example: `C:\Users\athairus\Documents\Prefix\x86_64-vc140`

### Qt Creator setup (from the Build & Run section)
1. Create a duplicate of the default kit
1. Make sure CMake is detected
1. Edit your kit's environment to look something like this. Note which have front slashes and which have back slashes:
    ```
CMAKE_INSTALL_PREFIX=C:/Users/athairus/Documents/Prefix/x86_64-vc140
PATH=C:\Users\athairus\Documents\Prefix\x86_64-vc140\bin;C:\gstreamer\1.0\x86_64\bin;${PATH}
PKG_CONFIG_PATH=C:\Users\athairus\Documents\x86_64-vc140\share\pkgconfig;C:\gstreamer\1.0\x86_64\lib\pkgconfig;${PKG_CONFIG_PATH} 
    ```

1. Add to CMake configuration
    ```
CMAKE_INSTALL_PREFIX:STRING=C:/Users/athairus/Documents/Prefix/x86_64-vc140
    ```

### Compile libraries
zlib and SDL2 both support CMake and should have no trouble compiling and installing to the prefix you created.

### Build Phoenix
You can now build Phoenix