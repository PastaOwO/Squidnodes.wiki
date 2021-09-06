# Basic Principles
The basic setup of the Squidnodes addon uses a main node group for almost everything, but also has the capacity to be combined with other nodegroups for effects like Transmission, Emission and others.

# The Nodes

## Splatoon BSDF
> ![Splatoon BSDF](https://user-images.githubusercontent.com/88918852/132158611-f92ab378-b5c6-4011-aa88-16fb933c023c.png)

The Splatoon BSDF the general use shader of Squidnodes. It includes all of the most common texture types for Splatoon models, and allows customisation and recoloring of textures. Essentially, it is used by importing the image textures for the model, setting the correct colour space for each one, and plugging them in where they should go.
The "Team Color" input is only used if a Team Color Texture is present, whereas the "Color" input can be used to tint the entire material.
When using alpha textures, remember to change the material settings so they work correctly, either by using Alpha Clip or Alpha Blend.

## Transmission BSDF
> ![Transmission BSDF](https://user-images.githubusercontent.com/88918852/132158878-732c3ba3-c8fb-472b-9143-15ea6a0b05c4.png)

The Transmission BSDF provides both glassy and subsurface transmission in one node. To change between the two, drag the "Transmission Type" slider, with a value of 0 representing subsurface and 1 representing glassy transmission types respectively.

At times, the transmission will be placed incorrectly. If this occurs, change the value of the "THC Invert" slider.

## Ink Splatter BSDF
> ![Ink Splatter BSDF](https://user-images.githubusercontent.com/88918852/132159033-cc812446-aabd-4ff6-8ebb-9d6604c34168.png)

The Ink Splatter BSDF is used to create the ink splatters on models as seen in Splatoon. Their use is somewhat complicated, and the process is laid out below:

> 1. Duplicate the object that you want to put ink on.
> 2. Create a new material on the duplicate object.
> 3. Add a solidify modifier to the duplicate. Set it so the boxes labelled "Fill" and "Rim Only" are ticked.
> 4. Adjust the height of the modifier until it looks right and apply it. 
> 5. Add the Ink Splatter BSDF to your new material, and plug it into the Material Output.
> 6. Change the material settings to Alpha Clip.
> 7. Import your 2cl texture and connect it to the appropriate input.
> 8. Go ahead and change the node settings until the material looks good.

Ta Da! All done.

## Effect BSDF
> ![Effect BSDF](https://user-images.githubusercontent.com/88918852/132159155-ac08d14e-cb6a-493a-960c-5d289059c04e.png)

The Effect BSDF is used to add shiny Fresnel-like highlights and other effects as seen particularly clearly on the Squid Sister's Dresses. A comparison of the dresses with and without the Effect BSDF applied is shown below:

![With Effects](https://user-images.githubusercontent.com/88918852/132159416-a6a8293a-63db-4408-af3e-8b832169a558.png) ![Without Effects](https://user-images.githubusercontent.com/88918852/132159535-6dc0baf2-0239-4ada-a961-1a0f4ad199e7.png)

If you don't want to tint the Effect BSDF's output, plug the hlt texture into the "HLT Tint" input along with the standard hlt input. The Effect BSDF almost always goes hand in hand with the FX Transform node group. For more info on how to use the Effect BSDF, go to the "Node Setups" page of this wiki.

## Emission BSDF
> ![Emission BSDF](https://user-images.githubusercontent.com/88918852/132159866-fc106487-74e2-446f-a0ea-1275f605f04e.png)

