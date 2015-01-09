#How-to compile OpenDungeons using Microsoft Visual Studio Express

Under windows, Ogre 1.9 is not downloadable as a library at the time I'm writing. It has to be compiled. Finding Boost libraries (required to compile Ogre) is also not that easy.
That's why we will download all the sources and compile everything.

###Tools required:

  * Visual Studio 2012 Express: http://www.microsoft.com/fr-ch/download/details.aspx?id=34673
  * CMake gui: http://www.cmake.org/cmake/resources/software.html
  * Tortoise HG (for Ogre): http://tortoisehg.bitbucket.org/
  * GIT Gui (for OD sources)

_For CMake, I recommend to Check the "Advanced" and "Grouped" check-boxes._

  * DirectX SDK (needed to compile Ogre): http://www.microsoft.com/en-us/download/details.aspx?id=6812

In this howto, we will create environment variables. To do it, right-click ```My computer``` then properties, click ```advanced```, then ```environment variables```. There, you can add the needed variables.

We will also create a path, in this how-to: ```C:\devMSVS``` where we will compile everything.  
If you use something else, take care to replace it accordingly.

Open a browser and create: ```C:\devMSVS```

###Boost

Downloaded the actual version 1.55 (which is the same version Ogre is using)
http://www.boost.org/users/download/

Unzip it in: ```c:/devMSVS```  
Open: ```Start Menu\Programs\Microsoft Visual Studio 2012\Visual Studio Tools```  
=> VS2012 x86 Native Tool Command Prompt  
```dos
cd c:\devMSVS\boost_1_55_0
bootstrap.bat
b2 --build-dir=c:\devMSVS\boost_1_55_0\build --build-type=complete stage
```
__Compiling Boost takes more that 1 hour so be patient__

To help CMake find Boost easily, create an environment variable:
```
BOOST_ROOT=C:/devMSVS/boost_1_55_0
```

### Ogre - Compilation/runtime dependencies
Go to: https://bitbucket.org/cabalistic/ogredeps

Click the download button on the right.
Once it is downloaded, unzip it in: ```C:\devMSVS\ogredeps```

Open CMake GUI and change:  
Where the source code is: ```C:/devMSVS/ogredeps```
Where the dependencies are built: ```C:/devMSVS/ogredeps/build```

Click Configure and choose ```Visual Studio 11```  
```CMAKE_INSTALL_PREFIX = C:/devMSVS/ogredeps/build/inst```  
Click ```Configure``` and then ```Generate```

Go to ```C:/devMSVS/ogredeps/build``` and open the ```.sln``` file with Visual Studio Express.  
Choose ```Release``` in the combo box. Right click INSTALL project and select ```Generate```  
Choose ```Debug``` in the combo box. Right click INSTALL project and select ```Generate```  

### Ogre
Open tortoise hg and click on: ```File -> Clone a repository```  
Source: ```https://bitbucket.org/sinbad/ogre/ -u v1-9```  
Destination: ```C:/devMSVS/ogre```  

Then, click on the ```Clone``` button.

Once ogre sources have been downloaded, open CMake GUI and change (first, we compile in **Release** mode)  
Where the source code is: ```C:/devMSVS/ogre```  
Where the libraries are built: ```C:/devMSVS/ogre/build```  
Click ```Configure``` and choose ```Visual Studio 11```  
```CMAKE_INSTALL_PREFIX = C:/devMSVS/ogre/build/sdk```  
```OGRE_DEPENDENCIES_DIR = C:/devMSVS/ogredeps/build/inst```  
uncheck ```OGRE_BUILD_RENDERSYSTEM_D3D11```  
uncheck ```OGRE_BUILD_RENDERSYSTEM_D3D9```  
Click on ```Configure``` and then ```Generate```

Go to ```C:/devMSVS/ogre/build``` and open the ''.sln'' file with Visual Studio Express.  
Choose ```Release``` in the combo box. Right-click INSTALL project and select ```Generate```  
Choose Debug in the combo box. Right-click INSTALL project and select ```Generate```  

To help CMake find Ogre easily, create an environment variable:
```
OGRE_SDK=C:/devMSVS/ogre/build/sdk
```

### CEGUI - Compilation/runtime dependencies
Go to: http://cegui.org.uk/download
Download cegui-deps-0.8.x-src.zip  
Unzip it in: ```C:/devMSVS/cegui-deps-0.8.x-src```

Then, you can open CMake gui and change those values:  
Where the source code is: ```C:/devMSVS/cegui-deps-0.8.x-src```  
Where the dependencies are built: ```C:/devMSVS/cegui-deps-0.8.x-src/build```  
Click on ```Configure``` and choose ```Visual Studio 11```
```CMAKE_INSTALL_PREFIX = C:/devMSVS/cegui-deps-0.8.x-src/build/inst```  
uncheck ```CEGUI_BUILD_EFFECTS11 (DirectX11)```
Click on ```Configure``` and then ```Generate.```

Go to ```C:/devMSVS/cegui-deps-0.8.x-src/build``` and open the ```.sln``` file with Visual Studio Express.  
Choose ```Release``` in the combo box. Right-click ALL_BUILD project and select ```Generate```.  
Choose ```Debug``` in the combo box. Right-click ALL_BUILD project and select ```Generate```.

Unfortunately, install project doesn't exists with CEGUI dependencies.  
They will be in: ```C:\devMSVS\cegui-deps-0.8.x-src\build\dependencies```


### CEGUI
Go to: http://cegui.org.uk/download  
Download CEGUI 0.8.3 (zip or tgz as you prefer)
Unzip it in: ```C:/devMSVS/cegui-0.8.3```  

Then, you can open CMake gui and change:  
Where the source code is: ```C:/devMSVS/cegui-0.8.3```  
Where the libraries are built: ```C:/devMSVS/cegui-0.8.3/build```  
Click on ```Configure``` and choose ```Visual Studio 11```.

```CMAKE_INSTALL_PREFIX = C:/devMSVS/cegui-0.8.3/build/inst```  
```CMAKE_PREFIX_PATH = C:/devMSVS/cegui-deps-0.8.x-src/build/dependencies```  
uncheck ```CEGUI_BUILD_PYTHON_MODULES```  
uncheck ```CEGUI_BUILD_RENDERER_DIRECT3D11```  
uncheck ```CEGUI_BUILD_RENDERER_DIRECT3D10```  
uncheck ```CEGUI_BUILD_RENDERER_DIRECT3D9```  
uncheck ```CEGUI_SAMPLES_USE_DIRECT3D10```  
uncheck ```CEGUI_SAMPLES_USE_DIRECT3D11```  
uncheck ```CEGUI_SAMPLES_USE_DIRECT3D10```  
uncheck ```CEGUI_SAMPLES_USE_DIRECT3D9```  
uncheck ```CEGUI_SAMPLES_ENABLED```  
check ```CEGUI_BUILD_RENDERER_OPENGL```  
check ```CEGUI_BUILD_XMLPARSER_EXPAT```  
check ```CEGUI_HAS_FREETYPE```  
Click on ```Configure``` again then ```Generate```.

Go to ```C:/devMSVS/cegui-0.8.3/build``` and open the ```.sln``` file with Visual Studio Express.  
Choose ```Release``` in the combo box. Right-click INSTALL project and select ```Generate```.  
Choose ```Debug``` in the combo box. Right-click INSTALL project and select ```Generate```  

To help CMake find CEGUI easily, create an environment variable:  
```
CEGUIDIR=C:/devMSVS/cegui-0.8.3/build/inst
```

### SFML
Open CMake gui and change (first, we compile in release mode)  
Where the source code is: ```C:/devMSVS/SFML-2.1```  
Where the libraries are built: ```C:/devMSVS/SFML-2.1/build```  
Click on ```Configure``` and choose ```Visual Studio 11```.

```CMAKE_INSTALL_PREFIX = C:/devMSVS/SFML-2.1/build/inst```  
Click on ```Configure``` again and then ```Generate```.

Go to: ```C:/devMSVS/SFML-2.1/build``` and open the ```.sln``` file with Visual Studio Express.  
Choose ```Release``` in the combo box. Right-click INSTALL project and select ```Generate```.  
Choose ```Debug``` in the combo box. Right-click INSTALL project and select ```Generate```.  

To help CMake find SFML easily, create an environment variable:
```
SFML_ROOT=C:/devMSVS/SFML-2.1/build/inst
```

### OpenAL
Open CMake gui and change (first, we compile in release mode):  
Where the source code is: ```C:/devMSVS/openal-soft-1.15.1```  
Where the libraries are built: ```C:/devMSVS/openal-soft-1.15.1/build```  
Click on ```Configure``` and choose ```Visual Studio 11```.

```CMAKE_INSTALL_PREFIX = C:/devMSVS/openal-soft-1.15.1/build/inst```  
Click on ```Configure``` again and then ```Generate```.

Go to ```C:/devMSVS/openal-soft-1.15.1/build``` and open the ```.sln``` file with Visual Studio Express.  
Choose ```Release``` in the combo box. Right-click INSTALL project and select ```Generate```.  
Choose ```Debug``` in the combo box. Right-click INSTALL project and select ```Generate```.

To help CMake find OpenAl easily, create an environment variable:
```
OPENALDIR=C:/devMSVS/openal-soft-1.15.1/build/inst
```

### OpenDungeon source

At last, you're not far from being done now. :)

Open your browser and go to: ```c:/```  
Right-click on ```devMSVS``` and choose ```git bash``` (you have to enable browser integration when you install git gui)

Download OD sources by entering: ```git clone -b development https://github.com/OpenDungeons/OpenDungeons.git od-src```  

Once the source is downloaded, you can open CMake gui and change:  
Where the source code is: ```C:/devMSVS/od-src``` 
Where the game binary is built: ```C:/devMSVS/od-bin``` 

Click on ```Configure``` and choose ```Visual Studio 11```  
__(if you set all the environment variables as said, everything should be found and no error should occur)__

Click on ```Configure``` again then ```Generate```.

Go to ```C:/devMSVS/od-bin``` and open the ```.sln``` file with Visual Studio Express.  
Choose ```Release``` in the combo box. Right-click on OpenDungeons project and select ```Generate```.  

Edit: ```plugins.cfg``` and ```plugins_d.cfg```  
At given line => ```PluginFolder=plugins```  
Change to: ```PluginFolder=```

At given line => ```Plugin=RenderSystem_Direct3D9```  
Change to: ```#Plugin=RenderSystem_Direct3D9```

Then, at last, we need to help OD to find all the required libraries. The simplest way to do that is to create an environment variable named ''PATH'' and to set all the dlls we built.  
If you have used ```c:/devMSVS``` as I did, you can set:  
```
PATH=C:\devMSVS\boost_1_55_0\stage\lib;C:\devMSVS\ogre\build\sdk\bin\debug;C:\devMSVS\ogre\build\sdk\bin\release;C:\devMSVS\cegui-0.8.3\build\inst\bin;C:\devMSVS\SFML-2.1\build\inst\bin;C:\devMSVS\cegui-deps-0.8.x-src\build\dependencies\bin;C:\devMSVS\od-src\dependencies\pthreads\lib
```

```OpenDungeons.exe``` should be in ```C:/devMSVS/od-bin/Release``` if you compiled in ```Release``` mode or ```C:/devMSVS/od-bin/Debug``` if you compiled in ```Debug``` mode.

You can launch it from the IDE. But if you launch it from the browser, make sure to copy it to: ```C:/devMSVS/od-bin``` first.

You can now play the game! :-)
