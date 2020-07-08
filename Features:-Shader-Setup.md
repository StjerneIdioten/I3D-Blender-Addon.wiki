### Locating the menu

To setup your shaders for export, you have to go to the material property panel of your selected object. There you will find the "I3D Shader Settings" panel. You have to have a material on the object for this menu to show and the settings will show for the 'active material', so the one that is marked in the materials menu.

![image](https://user-images.githubusercontent.com/11218511/86970644-00138a80-c170-11ea-9769-5ebe2a1f56f5.png)

### Usage

Once you have an active material, you will be presented with a field for entering a path to your shader file or using the filebrowser to find it. When you input something here the addon will do a quick check to see whether the file is valid xml and a shader file.

Assuming you have entered a path to a valid shader, you will get something like the following example (Using the default _vehicleShader.xml_)

![image](https://user-images.githubusercontent.com/11218511/86972220-e1fb5980-c172-11ea-97fd-cc17805c2029.png)

The addon reads in all variations, parameters and textures from the shader and sets them to their default values (as specified in the shader) It also assigns the first variation automatically, but you can change to any variation you want.
If you keep a parameter or texture to it's default values, then the exporter wont put it into the i3d file, since Giants Engine reads in the defaults anyway.

The addon also takes into account if you select the shader and its textures from the $data folder of FS and does the relative path substitution when exporting. It also treats the files as any other file and has the ability to copy it into your preferred folder structure (selectable in the export menu)

This feature will hopefully make your life a bit easier when doing FS mods, since you can specify it all in blender itself once and don't have to change things in GE upon every export from blender.

