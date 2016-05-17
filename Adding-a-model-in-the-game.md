# Short guideline for adding a model in Open Dungeons

## Finding the good size for a new model

Here, we assume you used Blender (or any tool) to export your model into the Ogre format. You should have a .mesh file and a .skeleton.

For setting up the mesh, we will use an Ogre tool called OgreMeshMagick. For windows, it can be downloaded here:
http://download.tuxfamily.org/opendungeons/Tools/OgreMeshMagick.zip

In this example, we will resize a mesh called Cultist.mesh.

The easiest way to add a new model is to add it in the main menu screen. That will allow to check that its size and its orientation are good.
The idea here will be to display in the screen an existing model more or less as tall as the one we want to include. For the Cultist (an evil sorcer), we will choose the wizard.

To display them on the center of the screen, at this moment, you can place them in position [4;-2] and [5;-2]

In theend, the model should be at the good size and it should face the screen.

**Adding the model to compare in the main menu screen:**
In the file config/mainmenuscene.cfg, add an entry at the end with the base model 
```
[RenderSceneGroup]
AddEntity	AddCreature1	Wizard.mesh	4	-2	0
AnimationTime	AddCreature1	Idle	-1
[/RenderSceneGroup]
```

**Adding the model to add in the main menu screen:**
In the file config/mainmenuscene.cfg, add an entry at the end with the base model. Note that we add it at a height of 0.5 to make sure it is visible even if upside down.
```
[RenderSceneGroup]
AddEntity	AddCreature2	Cultist.mesh	5	-2	0.5
[/RenderSceneGroup]
```

If you launch the game, you should see:

<img src="https://raw.githubusercontent.com/wiki/OpenDungeons/OpenDungeons/images/icon_howto/addCreature1.png" alt="Sample Icon" height="400" />

As we can see, the model is not facing the screen, we see its foots. We need to rotate if 90 degrees around the X axis.
To do that, we use OgreMeshMagick:
```
OgreMeshMagick transform -rotate=90/1/0/0 Cultist.mesh
```

After launching the game, we see:

<img src="https://raw.githubusercontent.com/wiki/OpenDungeons/OpenDungeons/images/icon_howto/addCreature2.png" alt="Sample Icon" height="400" />

The model is facing the screen. But it is much too big. We need to resize it. To do that, in the main menu screen, we will use a resize. Moreover, we can set the model on the ground to compare its size with the wizard.
We update the code adding our it:
```
[RenderSceneGroup]
AddEntity	AddCreature2	Cultist.mesh	5	-2	0
ResizeEntity	AddCreature2	0.2	0
[/RenderSceneGroup]
```

After launching the game, we see:

<img src="https://raw.githubusercontent.com/wiki/OpenDungeons/OpenDungeons/images/icon_howto/addCreature3.png" alt="Sample Icon" height="400" />

That's too small now. We can play with the size until we see it correct. In our case, 0.4 seems good:

<img src="https://raw.githubusercontent.com/wiki/OpenDungeons/OpenDungeons/images/icon_howto/addCreature4.png" alt="Sample Icon" height="400" />

Now that we have a size we are happy with, we can resize the model with OgreMeshMagick:
```
OgreMeshMagick transform -scale=0.4/0.4/0.4 Cultist.mesh
```

That's done, our model is correctly sized. We can remove the ResizeEntity command and test again:
```
[RenderSceneGroup]
AddEntity	AddCreature2	Cultist.mesh	5	-2	0.5
[/RenderSceneGroup]
```
The result should be the same.

Now, we can play some animations to check they are well.

## Testing a new model

Now that the model is at its final size, we can play te animations to check they are well. To do that, it is pretty easy. Just update the model code.
For example, to check animations "Walk" and "Dance":
```
[RenderSceneGroup]
AddEntity	AddCreature2	Cultist.mesh	5	-2	0
AnimationTime	AddCreature2	Walk	10
AnimationTime	AddCreature2	Dance	-1
[/RenderSceneGroup]
```

If you want to see the animations from a different angle, you can make the model face another direction using the TurnEntity command.
For example, to see it from its left size:
```
[RenderSceneGroup]
AddEntity	AddCreature2	Cultist.mesh	5	-2	0
TurnEntity	AddCreature2	none	-1	0	0	0
AnimationTime	AddCreature2	Walk	10
AnimationTime	AddCreature2	Dance	-1
[/RenderSceneGroup]
```
