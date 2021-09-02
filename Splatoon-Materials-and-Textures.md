# A Basic Rundown
Splatoon materials use a system of texturing known as PBR texturing. Essentially, this means that each model uses a series of textures that dictate different characteristics of their appearance. 

For example, a model might have a base texture that dictates the model's base colours, and it might have a metalness texture that dictates the model's metallic areas.

Each of these textures has a filename associated with them, and they each need to be handled in a different way.

# Color Space
One of the main aspects of handling files is ensuring that they are the set to correct color space. 
Essentially, a color space is a way for software to interpret color data. Blender provides a number of these, but only two are actually used with Splatoon textures, sRGB and Raw.

To set the color space of the texture, locate your image texture in the shader editor and expand it. Down the bottom of the node, there will be a small dropdown menu, providing a number of color spaces. 



# PBR Texture Breakdown
## Albedo Textures
> Filename: "alb"

> Colour Space: sRGB

Albedo textures are also known as base color textures, and essentially do just that. Almost every model has one.

## Team Color Textures

> Filename: "tcl"

> Color Splace: Raw

Team Color textures are used to apply color to certain areas of a model in addition to Albedo textures. 

## Ambient Occlusion Textures

> Filename: "ao"

> Color Space: sRGB

Ambient Occlusion (or AO for short) is used to add additional shadows to a model.

## Metalness Texture

> Filename: "mtl"

> Color Space: Raw

Metalness textures dictate how metallic parts of the model are. A very metallic shiny gray surface would look like stainless steel or silver, whereas a non-metallic version of the same surface would look like plastic.

## Roughness Texture

> Filename: "rgh"

> Color Space: Raw

Roughness textures outline how shiny or matte areas of a model are.

## Normal Texture

> Filename: "nrm/mfk"

> Color Space: Raw

Normal textures provide additional detail to a model's geometry, frequently used for clothing wrinkles and other fine detail. Textures with "mfk" in their filenames are Secondary Normal textures, and have specialised uses including glittery textures.

## Alpha Texture

> Filename: Varies

> Color Space: Raw/sRGB

Alpha textures add transparency to areas of a model. They are often used to hide parts of the body to reduce clipping. They can also be embedded in Albedo textures.

## Emmission Texture

> Filename: "emm"

> Color Space: sRGB

Emission textures create a "glow" on certain areas of the model. Occasionally, they use a different UV map than the Albedo texture.