## WIP
The version of CEGUI in Ubuntu 14.04+ doesn't work for some reason, not just for OD but many games.
This is tested with Ubuntu 14.04, but should work with 14.10 and 15.04
* Download CEGUI 0.8.4 http://cegui.org.uk/drupal/download/cegui-084
* Extract it and navigate to it from terminal.
* Install these deps (I copied this from MegaGlest CEGUI branch, not all of these is needed, but I'm not sure which one to remove)

`apt-get install build-essential cmake libsdl1.2-dev libalut-dev libgl1-mesa-dev libglu1-mesa-dev libvorbis-dev libx11-dev liblua5.1-0-dev libjpeg-dev libpng12-dev libcurl4-gnutls-dev libxml2-dev libircclient-dev libglew-dev libftgl-dev libfribidi-dev libvlc-dev libcppunit-dev libcegui-mk2-dev libglm-dev libglfw-dev libboost-all-dev libpython-all-dev`
* Write 
`cmake .`
* Write
`make`
(do `make -j4` if you have more than 4 cores since this process is a bit slow)
* Write
`sudo make install`

(seems to also work for CEGUI 0.8.7 on Ubuntu 16.04 [June 2018])