Material files are files used to described how to texture model files.  
They are located in the `materials/scripts` folder.  
The corresponding textures are located in: `materials/textures`.  
The model files (usually .mesh files) are located in: `models/`.

Ogre material system documentation can be found here:
http://www.ogre3d.org/docs/manual/manual_14.html

### The 'rtshader_system' technique

The Real Time Shader system (RTSS) is a system made by Ogre to be able to use prepared shaders files
depending on the OS (Window, Linux, ...) and the rendering engine (OpenGL, DirectX) chosen in a common language.

The second main purpose or the RTSS is to emulate Fixed pipeline shaders when GLSL isn't supported, of when the graphics drivers
doesn't support the needed GL extensions.

Currently in OD, we're using it to apply texture normals and diffuse on models.
You can have a look at the official documentation here:
http://www.ogre3d.org/tikiwiki/tiki-index.php?page=RT+Shader+System

<img src="https://raw.githubusercontent.com/wiki/OpenDungeons/OpenDungeons/images/todo.png" alt="" align="left" /> Some sample code on how materials are used should be added here.