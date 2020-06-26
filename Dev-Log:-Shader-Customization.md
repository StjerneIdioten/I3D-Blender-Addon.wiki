This dev log ties into the issues regarding [#3](/StjerneIdioten/I3D-Blender-Addon/issues/3). 

### Motivation

When you export your blender project into the I3D format it generates a file from scratch deleting any changes you might have made in GE(Giants Editor), which includes setting up your custom shaders for your materials, from the menu which can be seen in the following image:

![The shader menu of the Giants Editor](https://user-images.githubusercontent.com/11218511/85804892-1c183480-b74b-11ea-9549-e51a2ee44648.png)

When the file is saved from GE it will add a lot of information into the I3D file, which will the be kept as long as you don't re-export from blender. Often though, you will work in little steps and iteratively improve on your model and it is a tad bit annoying to have to repeatably set the shader settings.

### So what are the options here?

1. Don't create an I3D file from scratch, but update the existing one and don't delete fields unless the exporter does something to them
2. Include the shader stuff into the blender interface and export like everything else

Now I am more for option 2 since it cannot be guaranteed that the names of the objects and materials are kept intact between exports, so I would have to do some sort of mapping or trying to deduce where the settings belong upon exporting, which would be too much for too little functionality. I am also a fan of only opening GE if it is absolutely necessary. Doing a custom interface in blender ties the shader options to the materials themselves and not the names of the materials as well as it giving me the opportunity to make a prettier interface, than what GE supplies (Which shouldn't be too hard, just look at the picture!)

Don't get me wrong, non-destructive saving could be a viable feature somewhere in the future, but right now it is not on the agenda.

### First steps

So the first thing to do is figure out what we are expected to supply for GE to understand and properly read in the shader settings. I just put in some random settings in GE and then look at what it spat out into the I3D file, it gave the following:

![image](https://user-images.githubusercontent.com/11218511/85806586-b9756780-b74f-11ea-98fb-04f061b9bb1c.png)

It can be seen that the actual reference to the shader file used is just specified as a regular _file_, which is good news. Then the already established file export functionality can be reused and it already handles properly referencing files located inside of the FS data dir and doing the "$data" substitution. 

The _material_ itself gets two new attributes **'customShaderID'** which just references this shader file using the **ID** and **'customShaderVariation'**, which tells which variation of the shader is used (more on that later). The parameters you set for the shader should be saved as new children of the material with the **'CustomParameter'** tag and I suppose you can leave out fields that just have default values, since this is usually how the I3D format handles stuff.

### The custom shader format 

So as we saw in the previous section, we can both assign a variation of the shader and several parameters, _**but what is all this stuff**_?

To further know what we are working with, we should take a look into a shader file and see if we can't make some sense of it. I will use the **'vehicleShader.xml'** as an example, since this one seems to be the most widely used (at least for vehicle mods).

Opening the shader file and collapsing all of the main tags leaves you with the following:

![image](https://user-images.githubusercontent.com/11218511/85807490-5a652200-b752-11ea-80d9-aa529b8cba36.png)