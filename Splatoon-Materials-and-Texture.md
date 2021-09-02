# A Basic Rundown
Splatoon materials use a system of texturing known as PBR texturing. Essentially, this means that each model uses a series of textures that dictate different characteristics of their appearance. 

For example, a model might have a base texture that dictates the model's base colours, and it might have a metalness texture that dictates the model's metallic areas.

Each of these textures has a filename associated with them, and they each need to be handled in a different way.

# Color Space
One of the main aspects of handling files is ensuring that they are the set to correct color space. 
Essentially, a color space is a way for software to interpret color data. Blender provides a number of these, but only two are actually used with Splatoon textures, sRGB and Raw.

To set the color space of the texture, locate your image texture in the shader editor and expand it. Down the bottom of the node, there will be a small dropdown menu, providing a number of color spaces. 

![Image Texture Node](https://ibb.co/7WcTTgY)

# PBR Texture Breakdown
## Albedo Textures
> Filename: "alb"

> Colour Space: sRGB

Albedo textures are also known as base color textures, and essentially do just that. Almost every model has one.

## Team Color Textures

> Filename: "tcl"

> Color Splace: Raw

