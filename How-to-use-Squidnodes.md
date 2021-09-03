# Basic Principles
The basic setup of the Squidnodes addon uses a main node group for almost everything, but also has the capacity to be combined with other nodegroups for effects like Transmission, Emission and others.

# The Nodes

## Splatoon BSDF
> ![Splatoon BSDF](https://user-images.githubusercontent.com/88918852/131938519-7a326e4a-538a-48cf-bd86-da07b1626c87.png)

The Splatoon BSDF is essentially a general use shader. It includes all of the most common texture types for Splatoon models, and allows customisation and recoloring of textures. Essentially, it is used by importing the image textures for the model, setting the correct colour space for each one, and plugging them in where they should go. 
When using alpha textures, remember to change the material settings so they work correctly, either by using Alpha Clip or Alpha Blend.

## Transmission BSDF
> ![Transmission BSDF](
