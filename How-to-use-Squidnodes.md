# Basic Principles
The basic setup of the Squidnodes addon uses a main node group for almost everything, but also has the capacity to be combined with other nodegroups for effects like Transmission, Emission and others.

# The Nodes

## Splatoon BSDF
> ![Splatoon BSDF](https://user-images.githubusercontent.com/88918852/132158611-f92ab378-b5c6-4011-aa88-16fb933c023c.png)

The Splatoon BSDF the general use shader of Squidnodes. It includes all of the most common texture types for Splatoon models, and allows customisation and recoloring of textures. Essentially, it is used by importing the image textures for the model, setting the correct colour space for each one, and plugging them in where they should go.
The "Team Color" input is only used if a Team Color Texture is present, whereas the "Color" input can be used to tint the entire material.
When using alpha textures, remember to change the material settings so they work correctly, either by using Alpha Clip or Alpha Blend.

## Transmission BSDF
> ![Transmission BSDF]()

The Transmission BSDF provides both glassy and subsurface transmission in one node. To change between the two, drag the "Transmission Type" slider, 

## Ink BSDF
> ![Ink BSDF](https://user-images.githubusercontent.com/88918852/131939876-e7cb7378-5113-4024-a9c1-d79bd77bd2ba.png)

The Ink BSDF is used to create the ink splatters on models that can be seen in Splatoon. Their use is somewhat more complicated, and the process is laid out below:

> 1. Duplicate the object that you want to put ink on.
> 2. Create a new material on the duplicate object.
> 3. Add a solidify modifier to the duplicate. Set it so the boxes labelled "Fill" and "Rim Only" are ticked.
> 4. Adjust the height of the modifier until it looks right and apply it. 
> 5. Add the Ink BSDF to your new material, and plug it into the Material Output.
> 6. Change the material settings to Alpha Clip.
> 7. Import your 2cl texture and connect it to the appropriate input.
> 8. Go ahead and change the node settings until the material looks good.

Ta Da! All done.

## Shiny BSDF
?