#Linux how-to compile - openSUSE

##Disclaimer
This are only my personal notes made on openSUSE Factory. They should apply to other openSUSE releases, but versions or paths might differ.
Based on [[How to compile on Ubuntu]].

##Installation of dependencies

Install build tools and libs available from main distribution repository with

`sudo zypper in gcc-c++ cmake git libexpat-devel freetype-devel openal-soft-devel libopenal1`

We need the [games build service repository](https://en.opensuse.org/Games).
Browse [http://download.opensuse.org/repositories/games](http://download.opensuse.org/repositories/games) and look for your distribution version. Then add the corresponding repo with

`sudo zypper ar http://download.opensuse.org/repositories/games/openSUSE_<VER>/ "OpenSUSE Games" && sudo zypper ref`

e.g.

`sudo zypper ar http://download.opensuse.org/repositories/games/openSUSE_Factory/ "OpenSUSE Games" && sudo zypper ref`

Now install needed packages from the repository with

`sudo zypper in libOIS-devel libcegui-devel sfml2-devel libOgreMain-devel libOgrePaging-devel libOgreTerrain-devel libOgreProperty-devel libOgreRTShaderSystem-devel libOgreVolume-devel libOgreOverlay-devel`

##Checking out the Code

We use the path `$HOME/OpenDungeons` for installation of the game, where $HOME is your home directory, usually `/home/<username>`.

Check out OpenDungeons current stable with

`git clone -b stable https://github.com/OpenDungeons/OpenDungeons.git`

To use the development branch, replace `-b stable` with `-b development` in the above command.
Now you have a new directory `OpenDungeons` directly in your home directory.

##Configuring

Configuration should now run smoothly. We need to make sure to enable C++-2011 support.

`cd $HOME/OpenDungeons`

`cmake -DCMAKE_CXX_FLAGS=-std=gnu++11 .`

##Compiling

To compile, use

`cd $HOME/OpenDungeons`

`make -j<cores>`

where `<cores>` is the number of CPU cores of your system, or event this plus one, e.g. `make -j3` for a two core system.
If you do not know the number of cores, just use two, i.e. `make -j2`.
Now wait for the build to complete.

##Editing of the configuration file

We need to set the path to OpenGl renderer (RenderSystem_GL.so).
In my case, it is in `/usr/lib64/OGRE`.
If it is there on your system, everything should be fine, since this seems to be the default.
To see, if it is there actually, use

`ls -la /usr/lib64/OGRE/RenderSystem_GL.so`

If that command complains that it cannot find the file, you can use the command

`find /usr -name RenderSystem_GL.so`

to locate the file on your system.
Note that this might take a while.
Edit Line 4 of plugins.cfg and plugins_d.cfg to

`PluginFolder=<OGRE-dir>`

e.g.

`PluginFolder=/usr/lib64/OGRE`

##Starting

`cd $HOME/OpenDungeons`

`./opendungeons`
