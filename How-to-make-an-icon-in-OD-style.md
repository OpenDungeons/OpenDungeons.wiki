This tutorial will show how to create a basic icon for OpenDungeons’s rooms, creatures and so on. Nothing difficult but it should look nice enough. :)
The tutorial will use The Gimp as image editor but you should find equivalent options on Krita, and such…

__**- Get the base icon:**__

For instance, go to http://game-icons.net, and select your favourite one. I selected the chicken-leg and bird-twitter icons from there as examples and downloaded them in png format.

The icon there are in white with a black background. The goal is to turn the black part into a transparent background, and turn the white part into some red-metallic looking stuff.

<img src="https://raw.githubusercontent.com/wiki/OpenDungeons/OpenDungeons/images/icon_howto/bird-twitter.png" alt="Sample Icon" height="100" />

__**- In The Gimp:**__

**- Make sure the icon is in the right color mode (Select RGB).**
<img src="https://raw.githubusercontent.com/wiki/OpenDungeons/OpenDungeons/images/icon_howto/1_set_mode.png" alt="" height="100" />

**- Remove the black.**
<img src="https://raw.githubusercontent.com/wiki/OpenDungeons/OpenDungeons/images/icon_howto/2_remove_background.png" alt="" width="200" />
Select _‘Colors’ -> ‘Color to Alpha’_. In the new window, there is a color picker. Select the black color in it, and then select ok on the main Color to alpha window.

This will remove the black background without breaking the white outline. (We’re lucky, any other color than white would not have worked the same.)


**- Create a new transparent layer**
Either through the _‘Layer’_ menu or with the icon in layer window usually on the right. Make sure to select _‘Transparency’_ in the new layer options.


**- Select a metallic-stony-like enough texture**  
_(preferably with an open or compatible license like CC by SA 3.0 or CC by 3.0)._

<img src="https://raw.githubusercontent.com/wiki/OpenDungeons/OpenDungeons/images/icon_howto/3_rock_texture.png" alt="" height="100" align="left" />
For simplification purpose, I’ve been using the Rockc.png texture provided in the _‘materials/textures’_ folder.

Open it with the gimp and scale it to have the same size than the icon image. (_‘Image’ -> ‘Scale image’_)

**- Copy the image onto the icon’s upper layer.**
<img src="https://raw.githubusercontent.com/wiki/OpenDungeons/OpenDungeons/images/icon_howto/4_layer_options.png" alt="" width="200" />

Set the upper layer mode to _‘Multiply’_ so that only white part of the lower layer will painted.
I’ve set the opacity of the upper layer to ~50% as it is looking better.
 

**- Adjust the light/saturation to obtain a greyish while slightly red result.**
<img src="https://raw.githubusercontent.com/wiki/OpenDungeons/OpenDungeons/images/icon_howto/5_brightness.png" alt="" width="200" />
<img src="https://github.com/OpenDungeons/OpenDungeons/wiki/images/5_brightness.png" width="200" alt="" />

**- Merge the two layers and duplicate it**

Once you’re happy with the result, right-click on the upper layer and select _‘Merge down’_.

Then, click on the duplicate option below. You now have twice identical layers.

**- Create the shadow**
<img src="https://raw.githubusercontent.com/wiki/OpenDungeons/OpenDungeons/images/icon_howto/6_shadow.png" alt="" width="200" />

Select the lower layer, and then _‘Colors’ -> ‘Invert’_.

Then, select the Move tool (<img src="https://raw.githubusercontent.com/wiki/OpenDungeons/OpenDungeons/images/icon_howto/7_move_tool.png" alt="" />) and move the upper layer to obtain a south-east project shadow.
<img src="https://raw.githubusercontent.com/wiki/OpenDungeons/OpenDungeons/images/icon_howto/8_shadow2.png" alt="" width="200" />

Then make sure the layer size is reset to the image size: _‘Layer’ -> ‘Layer to image size’_. This will prevent weird stuff when later resizing.

Again, merge the two layers into one by right-clicking on the upper layer and select _‘Merge down’_.

Basically, you icon is ready. :)

**- Export into OD**

The room/creatures and trap icons are to be resized to 50x50 (respecting the potential ratio, of course.) so you can first do that: _‘Image’ -> ‘Scale image’._

Then, you should be able to export your image to a new file, or directly into OD’ icon main texture file: _‘gui/OpenDungeonsIcons.png’_.
Open it with Gimp, copy paste there and note the coordinates where you pasted your image.

Re-export the open dungeons icons textures with _‘File’ -> ‘Export…’_

**- Make CEGUI aware of your icon**

Open the _‘gui/OpenDungeonsIcons.imageset’_ file and add a line looking like the others with your custom icon name (which must be unique) and the different parameters needed:  
`<Image name="HatcheryButton" width="60" height="60" xPos="187" yPos="97" />`

The width and height must be 60, we made a 50x50 image to respect the buttons padding. The ''xPos'' and ''yPos'' are the top-left coordinates of the icon. Use coordinates centering the icon well when adding 60 to each.

Voilà !
