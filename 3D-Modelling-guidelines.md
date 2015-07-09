Short guidelines into modelling for Open Dungeons:


**Policount:**

In this game we will probably have lots of creatures on screen at the same time, for that reason models should limit ther poly count from 3000 to 5000, its fine if it goes up to something around 8000 polis for some unique creatures that will rarely spawn more than once per play. They get the luxury to look gorgeous due to their uniqueness, like the Emperor or Demon.


**Material:**
Ideally just one, with one texture containing the whole model in PNG format, having lots of textures and materials per each model would only clutter the material folder, a exception to this is a model that uses alpha layers, for it to properly work, a specific material that uses alphas needs to be created and assigned to the specific alpha part.
***Important*** Blender materials dont work out of the box, you need to copy the below code overwriting the original and change the values as needed for the enviroment ligths and texture names.

The reason is that alphas and normal maps dont work together, example material files from Spider Bed:

// SpiderBed genrated by blender2ogre 0.6.0
import RTSS/NormalMapping_MultiPass from "RTShaderSystem.material"
material SpiderBed : RTSS/NormalMapping_MultiPass
{
    receive_shadows on

    technique
    {
        pass lighting
        {
            // Override the normal map.
            rtshader_system
            {
                lighting_stage normal_map SpiderBedNormal.png object_space 0 bilinear 1 -1.0
            }
        }

        pass decal
        {
            ambient 0.8 0.8 0.8 1.0
            diffuse 0.65 0.65 0.65 1.0
            specular 0.1 0.1 0.1 0.0 2.0
            emissive 0.0 0.0 0.0 0.0

            texture_unit decalmap
            {
                texture SpiderBed.png
                tex_address_mode wrap
                scale 1.0 1.0
                colour_op modulate
            }
        }
    }
}
Alpha from the same model:
// SpiderBedWeb genrated by blender2ogre 0.6.0

material SpiderBedWeb 
{
    receive_shadows on 
    technique
    {
        pass
        {
            ambient 0.8 0.8 0.8 1.0
            diffuse 0.8 0.8 0.8 1.0
            specular 0.0 0.0 0.0 1.0 12.5
            emissive 0.0 0.0 0.0 1.0

            scene_blend alpha_blend
            depth_write off
            cull_hardware none
            cull_software none
            texture_unit
            {
                texture SpiderBed.png
                tex_address_mode wrap
                filtering trilinear
                colour_op alpha_blend
            }
        }
    }
}

**Tricks:**
- Blender has a "Decimator" modifier that lowers the poly count of any model without affecting too much the overall shape.
- If the model is a creature that uses weapons you need to see this tutorial so the weapon can be upgraded or swapped:
https://github.com/OpenDungeons/OpenDungeons/wiki/How-to-import-models-in-OD
- Its possible to make normal maps from a texture using a plugging for Photoshop (Nvidia normal map filter) Gimp also has its own normap map creator plugging.


Once all is done, it has to be exported as instructed here:
https://github.com/OpenDungeons/OpenDungeons/wiki/How-to-import-models-in-OD

