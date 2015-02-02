#Building from Sources

##Building OpenDungeons

N.B.: OpenDungeons requires C++11 features.

Each compiler has it's C++0x or C++11 flag, for GNU g++ it's :
`g++ --std=c++11`
On CMake, make sure to add that to the `CMakeCxxFlags`.

###Linux

On linux, `cmake .` and `make` should make you able to compile the game.

More detailed compile instructions:

  * [[How to compile on Ubuntu]]

###Windows

  * [[How to compile using MSVC Express 2013]]
  * [[How to compile using MingW tools]]


###Mac OSX

<img src="https://raw.githubusercontent.com/wiki/OpenDungeons/OpenDungeons/images/todo.png" alt="" />

##Dependencies

The current dependencies used for any OS are:

  * Ogre - Version 1.9.x
  * CEGUI - Version 0.8.x
  * Boost (same version than the one used by Ogre)
  * SFML - Version 2.x
  * OpenAL (Required by SFML)

- Included in the repository (in `dependencies/`):
  * AngelScript
  * TinyGetText

###Linux

None in particular.

###Windows

- Included in the repository (in `dependencies/`):
  * pthread is needed for Windows only.


###Mac OSX

<img src="https://raw.githubusercontent.com/wiki/OpenDungeons/OpenDungeons/images/todo.png" alt="" />