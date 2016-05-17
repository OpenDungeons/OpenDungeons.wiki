# Short guideline for adding a model in Open Dungeons

Here, we assume you used Blender (or any tool) to export your model into the Ogre format. You should have a .mesh file and a .skeleton.

In this example, we will resize a mesh called Cultist.mesh.

The easiest way to add a new model is to add it in the main menu screen. That will allow to check that its size and its orientation are good.
The idea here will be to display in the screen an existing model more or less as tall as the one we want to include. For the Cultist (an evil sorcer), we will choose the wizard.

To display them on the center of the screen, at this moment, you can place them in position [4;-2] and [5;-2]

**Adding the model to compare in the main menu screen:**
In the file config/mainmenuscene.cfg, add an entry at the end with the base model 
```
[RenderSceneGroup]
AddEntity	AddCreature1	Wizard.mesh	4	-2	0
AnimationTime	AddCreature1	Idle	-1
[/RenderSceneGroup]
```

**Adding the model to add in the main menu screen:**
In the file config/mainmenuscene.cfg, add an entry at the end with the base model 
```
[RenderSceneGroup]
AddEntity	AddCreature2	Cultist.mesh	5	-2	0
[/RenderSceneGroup]
```


