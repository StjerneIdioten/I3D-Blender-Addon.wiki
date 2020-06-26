This dev log ties into the issues regarding [#3](/StjerneIdioten/I3D-Blender-Addon/issues/3). 

## Groundwork
This section describes the initial resource gathering and definitions used for the rest of the implementation. It has no implementation details but just serves to lay down a foundation of information about what we are dealing with. With perhaps a thing or two about which direction it would be smart to take for the implementation.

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

It can be seen that it contains four overall sections and I will go through them one by one to explain how the connect with each other.

#### Parameters

Expanding the parameter section we are met with this view (I had to shrink it to fit on the page):

![image](https://user-images.githubusercontent.com/11218511/85807734-10c90700-b753-11ea-952e-496efc327edc.png)

These are **_ALL_** the parameters available for this particular shader, but they are not necessarily all used for every variation of the shader. Most of the definitions are self explanatory such as **'defaultValue'**, **'minValue'** and **'maxValue'**, but some does leave some confusion such as **'group'**. I mentioned that not all variations use all of the parameters. To do this Giants has defined the parameters to belong to certain _groups_ and the variations can then define which _groups_ they will be using, which in turn tells GE which parameters to add to the GUI. From the looks of it GE allows up to 18 different parameters (at least that is how many spots there are in the GUI)

#### Textures

Expanding the textures section we can see that this functions very similarly to the parameters, with the exception that the texture can contain a path to a file (if not using the default one). So we need to get some filepicker action going in blender ;-) I also tried to switch to a variation that uses one of the texture fields and then changing the texture path and it uses the same system of specifying a file in the I3D file, which again is already supported fully.

![image](https://user-images.githubusercontent.com/11218511/85808201-6f42b500-b754-11ea-88f6-00877c7c0e82.png)

#### VertexAttributes

These are a bit special in that it isn't some parameter we set on the material, but rather individual attributes for the vertices themselves. This isn't a trivial thing to add, but to be honest I don't know how many custom vertex attributes there exist across the various shaders? The things we see in the this particular shader are already a part of the exporter. So if you have a uv on your mesh (which you will have per default in blender no matter what) or if you specify a color for a vertex, then this will get exported. I am probably not gonna delve to deep into this and will tackle it if someone reports and issue where they need some extra vertex thing specified.

![image](https://user-images.githubusercontent.com/11218511/85808509-5e467380-b755-11ea-9481-7e940f4c6883.png)

#### Variations

Here comes the actual thing that defines which parameters a given variation needs. As can be seen it is just a single tag with an attribute defining its name and a tag to specify which parameter groups it uses. The body of the element just contains a CDATA block with some setup stuff for the shader (to actually toggle the variation in the code), which we don'r really care for since I ain't trying to actually run the shader.

![image](https://user-images.githubusercontent.com/11218511/85808723-0ceab400-b756-11ea-8b7c-84bd2d3a24cd.png)

#### CodeInjections

The last block is specified a bit strangely under the element _'LodLevel'_, which then contains a _'CodeInjections'_ element. This is where all of the actual shader code is defined and we really don't care about this section for our purposes.

![image](https://user-images.githubusercontent.com/11218511/85808928-98644500-b756-11ea-92c5-69b3f6b2461c.png)

## Proposed solution
This section describes what I would like to implement for this and the headache of actually getting it to work is described further on in the implementation section.

## Implementation
This is where we bang our head against the wall trying to get blender to do what we want it to do.

