Under windows, Ogre 1.9 is not downloadable as a library at the time I'm writing. It has to be compiled. Finding Boost libraries (required to compile Ogre) is also not that easy.
That's why we will download all the sources and compile everything.

__Tools required :__
  * CMake gui (Version 3.0 minimum): http://www.cmake.org/cmake/resources/software.html
  * Tortoise HG (for Ogre): http://tortoisehg.bitbucket.org/
  * GIT Gui (for OD sources)
  * DirectX SDK (needed to compile Ogre): http://www.microsoft.com/en-us/download/details.aspx?id=6812
  * MinGW (Actually, I used the version 4.8.1): http://sourceforge.net/projects/mingw/files/Installer/

Make sure to include the C++ compiler.  
You should check the "MSYS Basic System"

For CMake, I recommend checking the `Advanced` and `Grouped` check-boxes.


In this howto, we will create environment variables. To do it, right-click on `My computer` then `Properties`, click on `Advanced`, and then `environment variables`. There, you can add the needed variables.

In this howto, I will create a path: `C:\devMinGW` where I will compile everything. If you use something else, you'll need to replace it accordingly.
Create the directory: `C:\devMinGW`

Open a DOS shell `cmd.exe` (Click on `Start` -> `Execute`, write `cmd` and press `Enter`).

### Boost
We'll use version 1.55: http://www.boost.org/users/download/

Unzip it in:: `c:/devMinGW`

Using the shell:  
`cd boost_1_55_0`  
`bootstrap.bat gcc`  
`b2 --build-dir=C:\devMinGW\boost_1_55_0\build toolset=gcc --build-type=complete stage`

**Compiling Boost takes more that 1 hour so be patient**

To help CMake find easily boost, create an environment variable: `BOOST_ROOT=c:/devMinGW/boost_1_55_0`

### Ogre compilation/Runtime dependencies
Go to: https://bitbucket.org/cabalistic/ogredeps

Click on the download button on the right.
Once it is downloaded, unzip it in: `C:\devMinGW\ogredeps`

Open CMake GUI and change (first, we compile in release mode)  
Where the source code is: `C:/devMinGW/ogredeps`  
Where the libraries will be built: `C:/devMinGW/ogredeps/build/rel`

Click `Configure` and choose `MinGW Makefile`.  
`CMAKE_BUILD_TYPE = Release`  
`CMAKE_INSTALL_PREFIX = C:/devMinGW/ogredeps/build/inst`  

Click `Configure` again and then `Generate`.

In the dos prompt:  
`cd C:/devMinGW/ogredeps/build/rel`  
`mingw32-make install`

Then, we compile in Debug mode  
Where the source code is: `C:/devMinGW/ogredeps`  
Where the libraries will be built: `C:/devMinGW/ogredeps/build/dbg`  
Click on `Configure` and choose `MinGW Makefile`  
`CMAKE_BUILD_TYPE = Debug`  
`CMAKE_INSTALL_PREFIX = C:/devMinGW/ogredeps/build/inst`  

Click on `Configure` again, and then on `Generate`.

In the dos prompt:  
`cd C:/devMinGW/ogredeps/build/dbg`  
`mingw32-make install`

### Ogre
Open tortoise hg and click on: `File` -> `Clone a repository`  
Source: `https://bitbucket.org/sinbad/ogre/ -u v1-9`  
or download the repository 1.9 branch: https://bitbucket.org/sinbad/ogre/get/v1-9-0.zip  
Destination: `C:/devMinGW/ogre`

Then, click on the `Clone` button
Once ogre sources have been downloaded, open CMake GUI and change (first, we compile in release mode)  
Where the source code is: `C:/devMinGW/ogre`  
Where the libraries will be built: `C:/devMinGW/ogre/build/rel`  
Click on ''Configure'' and choose `MinGW Makefile`.  
`CMAKE_BUILD_TYPE = Release`  
`CMAKE_INSTALL_PREFIX = C:/devMinGW/ogre/build/sdk`  
`OGRE_DEPENDENCIES_DIR = C:/devMinGW/ogredeps/build/inst`  
uncheck `OGRE_BUILD_RENDERSYSTEM_D3D11` (there are header problems with MinGW)  
uncheck `OGRE_BUILD_RENDERSYSTEM_D3D9`  
Make sure the option `OGRE_BUILD_COMPONENT_OVERLAY` is available and checked.
If not, then add all the freetype include and (static) library path and filenames and click on `Configure` again.  
Make also sure to provide the freeimage include directory and (static - *.a) release and debug library location. Other Ogre won't be able to use png files.  
Click on `Configure`, and then on `Generate`.

In the dos prompt:  
`cd C:/devMinGW/ogre/build/rel`  
`mingw32-make install`

Then, we compile in Debug mode:  
Where the source code is: `C:/devMinGW/ogre`  
Where the libraries will be built: `C:/devMinGW/ogre/build/dbg`  
Click on `Configure` and choose `MinGW Makefile`.  
`CMAKE_BUILD_TYPE = Debug`  
`CMAKE_INSTALL_PREFIX = C:/devMinGW/ogre/build/sdk`  
`OGRE_DEPENDENCIES_DIR = C:/devMinGW/ogredeps/build/inst`  
uncheck `OGRE_BUILD_RENDERSYSTEM_D3D11` (there are header problems with MinGW)  
uncheck `OGRE_BUILD_RENDERSYSTEM_D3D9`  
Make sure the option `OGRE_BUILD_COMPONENT_OVERLAY` is available and checked.
If not, then add all the freetype include and (static) library path and filenames and click on `Configure` again.  
Make also sure to provide the freeimage include directory and (static - *.a) release and debug library location. Other Ogre won't be able to use png files.  
Click on `Configure`, and then on `Generate`.  

In the dos prompt:  
`cd C:/devMinGW/ogre/build/dbg`  
`mingw32-make install`

To help CMake find easily ogre, create an environment variable: `OGRE_SDK=C:/devMinGW/ogre/build/sdk`

### CEGUI - Compilation/runtime dependencies
Go to: http://cegui.org.uk/download

Download: `cegui-deps-0.8.x-src.zip`  
Unzip it in: `C:/devMinGW/cegui-deps-0.8.x-src`

The sources doesn't compile with MinGW as I write this howto. To fix it, open `pngwin.def`  
`C:/devMinGW/cegui-deps-0.8.x-src/src/libpng-1.4.7/scripts/pngwin.def`

=> FIX : remove line 3 which contains:  
`LIBRARY`

There is another similar problem with: `libexpat.def`  
`C:/devMinGW/cegui-deps-0.8.x-src/src/expat-2.0.1/lib/libexpat.def`

=> FIX : remove line 3:  
`LIBRARY`

Then, you can open CMake gui and change (first, we compile in release mode)  
Where the source code is: `C:/devMinGW/cegui-deps-0.8.x-src`  
Where the libraries will be built: `C:/devMinGW/cegui-deps-0.8.x-src/build/rel`  
Click on `Configure` and choose `MinGW Makefile`  
`CMAKE_BUILD_TYPE = Release`  
`CMAKE_INSTALL_PREFIX = C:/devMinGW/cegui-deps-0.8.x-src/build/inst`  
uncheck `CEGUI_BUILD_EFFECTS11` (DirectX11)  
Click on `Configure`, and then on `Generate`.

In the dos prompt:  
`cd C:/devMinGW/cegui-deps-0.8.x-src/build/rel`  
`mingw32-make`

Then, we compile in Debug mode:  
Where the source code is: `C:/devMinGW/cegui-deps-0.8.x-src`  
Where the libraries will be built: `C:/devMinGW/cegui-deps-0.8.x-src/build/dbg`  
Click on `Configure` and choose `MinGW Makefile`  
`CMAKE_BUILD_TYPE = Debug`  
`CMAKE_INSTALL_PREFIX = C:/devMinGW/cegui-deps-0.8.x-src/build/inst`  
uncheck `CEGUI_BUILD_EFFECTS11` (DirectX11)  
Click on `Configure`, and then on `Generate`.

In the dos prompt:  
`cd C:/devMinGW/cegui-deps-0.8.x-src/build/dbg`  
`mingw32-make`

Unfortunately, make install doesn't exists with CEGUI dependencies. Thus, you have to copy manually the dependencies (and merge debug and release):  
Copy: `C:\devMinGW\cegui-deps-0.8.x-src\build\rel\dependencies` -> `C:\devMinGW\cegui-deps-0.8.x-src\build\dependencies`  
Copy: `C:\devMinGW\cegui-deps-0.8.x-src\build\dbg\dependencies` -> `C:\devMinGW\cegui-deps-0.8.x-src\build\dependencies`


### CEGUI
Go to: http://cegui.org.uk/download  
Download CEGUI 0.8.3 (zip or tgz as you prefer)  
Unzip it in: `C:/devMinGW/cegui-0.8.3`

The sources doesn't compile with MinGW as I write this howto. To fix it, open `CMakeLists.txt`:  
`C:\devMinGW\cegui-0.8.3\cegui\src\CMakeLists.txt`

First Problem (Windows Specific and fixed in cegui 0.8.4): `ld.exe cannot find -lDbgHelp`  
Fix: Open file `CMakeLists.txt` in `cegui-0.8.3/cegui/src/` and on line(78) change:  
`cegui_target_link_libraries(${CEGUI_TARGET_NAME} winmm debug DbgHelp)`  
To:  
`cegui_target_link_libraries(${CEGUI_TARGET_NAME} ${CMAKE_DL_LIBS})`

Second Problem (Windows Specific and fixed in cegui 0.8.4): `undefined reference to 'timeGetTime'`  
Fix: Edit file `C:\devMinGW\cegui-0.8.3\cegui\src\SimpleTimer.cpp` by changing:  
line 30 : `#if defined(__WIN32__) || defined(_WIN32)`  
To :  
`#if (defined(__WIN32__) || defined(_WIN32)) && (not defined __MINGW32__)`  
and line 37 :  
`#elif defined(__linux__) || defined(__APPLE__) || defined(__FreeBSD__) || defined(__NetBSD__) || defined(__HAIKU__) || defined(__CYGWIN__)`  
To:  
`#elif defined(__linux__) || defined(__APPLE__) || defined(__FreeBSD__) || defined(__NetBSD__) || defined(__HAIKU__) || defined(__CYGWIN__) || defined(__MINGW32__)`

Then, you can open CMake gui and change (first, we compile in release mode)  
Where the source code is: `C:/devMinGW/cegui-0.8.3`  
Where the libraries will be built: `C:/devMinGW/cegui-0.8.3/build/rel`  
Click on `Configure` and choose `MinGW Makefile`.  
`CMAKE_BUILD_TYPE = Release`  
`CMAKE_INSTALL_PREFIX = C:/devMinGW/cegui-0.8.3/build/inst`  
`CMAKE_PREFIX_PATH = C:/devMinGW/cegui-deps-0.8.x-src/build/dependencies`  
uncheck `CEGUI_BUILD_PYTHON_MODULES`  
uncheck `CEGUI_BUILD_RENDERER_DIRECT3D11`  
uncheck `CEGUI_BUILD_RENDERER_DIRECT3D10`  
uncheck `CEGUI_BUILD_RENDERER_DIRECT3D9`  
uncheck `CEGUI_SAMPLES_USE_DIRECT3D10`  
uncheck `CEGUI_SAMPLES_USE_DIRECT3D11`  
uncheck `CEGUI_SAMPLES_USE_DIRECT3D10`  
uncheck `CEGUI_SAMPLES_USE_DIRECT3D9`  
uncheck `CEGUI_SAMPLES_ENABLED`  
check `CEGUI_BUILD_RENDERER_OPENGL`  
check `CEGUI_BUILD_RENDERER_OGRE`  
check `CEGUI_BUILD_XMLPARSER_EXPAT`  
check `CEGUI_HAS_FREETYPE`  
check `CEGUI_BUILD_IMAGECODEC_SILLY` if not already done.  
Click on `Configure`, and then on `Generate`.

In the dos prompt:  
`cd C:/devMinGW/ogre/build/rel`  
`mingw32-make install`

Then, we compile in Debug mode:  
Where the source code is: `C:/devMinGW/cegui-0.8.3`  
Where the libraries will be built: `C:/devMinGW/cegui-0.8.3/build/dbg`  
Click on `Configure` and choose `MinGW Makefile`.  
`CMAKE_BUILD_TYPE = Debug`  
`CMAKE_INSTALL_PREFIX = C:/devMinGW/cegui-0.8.3/build/inst`  
`CMAKE_PREFIX_PATH = C:/devMinGW/cegui-deps-0.8.x-src/build/dependencies`  
uncheck `CEGUI_BUILD_PYTHON_MODULES`  
uncheck `CEGUI_BUILD_RENDERER_DIRECT3D11`  
uncheck `CEGUI_BUILD_RENDERER_DIRECT3D10`  
uncheck `CEGUI_BUILD_RENDERER_DIRECT3D9`  
uncheck `CEGUI_SAMPLES_USE_DIRECT3D10`  
uncheck `CEGUI_SAMPLES_USE_DIRECT3D11`  
uncheck `CEGUI_SAMPLES_USE_DIRECT3D10`  
uncheck `CEGUI_SAMPLES_USE_DIRECT3D9`  
uncheck `CEGUI_SAMPLES_ENABLED`  
check `CEGUI_BUILD_RENDERER_OPENGL`  
check `CEGUI_BUILD_RENDERER_OGRE`  
check `CEGUI_BUILD_XMLPARSER_EXPAT`  
check `CEGUI_HAS_FREETYPE`  
check `CEGUI_BUILD_IMAGECODEC_SILLY` if not already done.  
Click on `Configure`, and then on `Generate`.

In the dos prompt:  
`cd C:/devMinGW/ogre/build/dbg`  
`mingw32-make install`

To help CMake find easily CEGUI, create an environment variable: `CEGUIDIR=C:/devMinGW/cegui-0.8.3/build/inst`

### SFML
You can download the latest stable version here: http://www.sfml-dev.org/files/SFML-2.2-sources.zip  
Open CMake gui and change (first, we compile in release mode)  
Where the source code: `C:/devMinGW/SFML-2.1`  
Where the libraries will be built: `C:/devMinGW/SFML-2.1/build/rel`  
Click on `Configure` and choose `MinGW Makefile`  
`CMAKE_BUILD_TYPE = Release`  
`CMAKE_INSTALL_PREFIX = C:/devMinGW/SFML-2.1/build/inst`  
Click on `Configure`, and then on `Generate`.

In the dos prompt:  
`cd C:/devMinGW/SFML-2.1/build/rel`  
`mingw32-make install`

Then, we compile in Debug mode:  
Where the source code is: `C:/devMinGW/SFML-2.1`  
Where the libraries will be built: `C:/devMinGW/SFML-2.1/build/dbg`  
Click on `Configure` and choose `MinGW Makefile`  
`CMAKE_BUILD_TYPE = Debug`  
`CMAKE_INSTALL_PREFIX = C:/devMinGW/SFML-2.1/build/inst`  
Click on `Configure`, and then on `Generate`.

In the dos prompt:  
`cd C:/devMinGW/SFML-2.1/build/dbg`  
`mingw32-make install`

To help CMake find easily SFML, create an environment variable: `SFML_ROOT=C:/devMinGW/SFML-2.1/build/inst`

### OpenAL
Where to download: http://sourceforge.net/projects/openal-soft/files/openal-soft/  
Open CMake gui and change (first, we compile in release mode):  
Where the source code is: `C:/devMinGW/openal-soft-1.15.1`  
Where the libraries will be built: `C:/devMinGW/openal-soft-1.15.1/build/rel`  
Click on `Configure` and choose `MinGW Makefile`.  
`CMAKE_BUILD_TYPE = Release`  
`CMAKE_INSTALL_PREFIX = C:/devMinGW/openal-soft-1.15.1/build/inst`  
Click on `Configure`, and then on `Generate`.

In the dos prompt:  
`cd C:/devMinGW/openal-soft-1.15.1/build/rel`  
`mingw32-make install`

Then, we compile in Debug mode:  
Where the source code is: `C:/devMinGW/openal-soft-1.15.1`  
Where the libraries will be built: `C:/devMinGW/openal-soft-1.15.1/build/dbg`  
Click on `Configure` and choose `MinGW Makefile`.  
`CMAKE_BUILD_TYPE = Debug`  
`CMAKE_INSTALL_PREFIX = C:/devMinGW/openal-soft-1.15.1/build/inst`  
Click on `Configure`, and then on `Generate`.

In the dos prompt:  
`cd C:/devMinGW/openal-soft-1.15.1/build/dbg`  
`mingw32-make install`

To help CMake find easily OpenAl, create an environment variable: `OPENALDIR=C:/devMinGW/openal-soft-1.15.1/build/inst`


### OpenDungeons sources
Finally!

Open your browser and go to: `c:/`  
Right-click on the folder `devMinGW` and choose `git bash` (you have to enable browser integration when you install git gui).  
Download OD sources by entering: `git clone -b development https://github.com/OpenDungeons/OpenDungeons.git od-src`  

You can then open CMake gui and change:  
Where the source code is: `C:/devMinGW/od-src`  
Where the binary will be built: `C:/devMinGW/od-bin`  
Click on `Configure` and choose `MinGW Makefile`.  
**(if you set all the environment variables as said, everything should be found and no error should occur.)**

There, you can change from release or debug as you wish:  
`CMAKE_BUILD_TYPE = Release`  
`CMAKE_CXX_FLAGS = -std=gnu++11`  
Click on `Configure`, and then on `Generate`.

In the dos prompt:  
`cd C:/devMinGW/openal-soft-1.15.1/build/rel`  
`mingw32-make`

Edit `plugins.cfg` and `plugins_d.cfg`:
=> `PluginFolder=plugins`  
To: `PluginFolder=`

Then, at last, we need to help OD to find all the required libraries. The simplest way to do that is to create an environment variable named PATH and to set all the dlls we built.  
If you have used `c:/devMinGW` as I did, you can set:
`PATH=C:\devMinGW\boost_1_55_0\stage\lib;C:\devMinGW\ogre\build\sdk\bin\debug;C:\devMinGW\ogre\build\sdk\bin\release;C:\devMinGW\cegui-0.8.3\build\inst\bin;C:\devMinGW\SFML-2.1\build\inst\bin;C:\devMinGW\cegui-deps-0.8.x-src\build\dependencies\bin;C:\devMinGW\od-src\dependencies\pthreads\lib`

You can now launch `OpenDungeons.exe` :-D
