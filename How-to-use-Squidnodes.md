# Basic Principles
The basic setup of the Squidnodes addon uses a main node group for almost everything, but also has the capacity to be combined with other node groups for effects like Transmission, Emission and others.

# Shaders

## Splatoon BSDF
> ![Splatoon BSDF](https://user-images.githubusercontent.com/88918852/147867938-7168a4db-2d04-4182-a2ea-ceb9d57e5cbd.png)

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

If you don't want to tint the Effect BSDF's output, plug the HLT texture into the "HLT Tint" input along with the standard HLT input. The Effect BSDF almost always goes hand in hand with the FX Transform node group. For more info on how to use the Effect BSDF, go to the "Node Setups" page of this wiki.

## Emission BSDF
> ![Emission BSDF](https://user-images.githubusercontent.com/88918852/132159917-670c4c4f-e22f-451f-8c02-43d00f8cc9b9.png)

The Emission BSDF creates "Glowy" areas on a model. Both intensity and color of emission can be controlled through this node, but keep in mind that some models use a different UV map for emission textures. For more info on this, see the "Node Setups" page of the Squidnodes wiki.

## Lightwarp BSDF
> ![Lightwarp BSDF](https://user-images.githubusercontent.com/88918852/132160092-cd00bca1-c0bd-493a-be36-b7586384979b.png)

The Lightwarp BSDF allows the use of RFT/Lightwarp textures on a model. Essentially, these are Fresnel textures, and the Lightwarp BSDF provides controls for the intensity of the effect. RFT textures are fairly uncommon on Splatoon models.

# Quick BSDFs

## QuickEyeball
> ![QuickEyeball](https://user-images.githubusercontent.com/88918852/147867927-9da3affb-36d8-4387-8e1d-9932f68c96a8.png)

Eyes in Splatoon use a different method of Team Color texturing than other models, so this node group facilitates recolouring eyes without excessive amounts of nodes outside the node groups. It also integrates eye movement into the same node.

This group is only used in Player Models, Non-Player Models use the standard Splatoon BSDF and Eye Transform node groups.

## QuickTeamcolor
> ![QuickTeamcolor](https://user-images.githubusercontent.com/88918852/147867959-49a255f9-6cb9-49a9-9ec0-c260d94434d6.png)

Splatoon Player Models use one set of textures for all eyebrows/mouths, no matter the gender/species of the model. This group has these textures embedded, so all you need to do is choose the colours. 

This system is not used for Non-Player Models, whose mouths use their skin material and eyebrows use their hair material.

## QuickHair
> ![QuickHair](https://user-images.githubusercontent.com/88918852/147868079-f467ecf5-6f65-427f-82c4-5ac5ecdff5a0.png)

Hair in Splatoon uses a Fresnel effect within the spots on the ends. This node group allows this to work without needing to set up additional nodes to achieve the effect.

The Fresnel effect is not used for Non-Player Models, they should use other node groups in conjunction with the Splatoon BSDF and other node groups to shade hair.

# Adjustments

## FX Transform
> ![FX Transform](https://user-images.githubusercontent.com/88918852/132161131-98605f5f-2631-4ae0-86cc-d858ab917495.png)

FX Transform is a crucial node group, used in many models. It is responsible for many textures, most notably HLT textures. To use it, plug the node's "Vector" output into the "Vector" input of the applicable image texture/s, like so:

![FX Transform Setup](https://user-images.githubusercontent.com/88918852/132161354-200ed5c8-02b2-43cc-9892-d6d5abc65212.png)

The "Normal Map" input won't always be used, try using FX transform with and without the normal map connected to see what looks best. More info can be found on the "Node Setups" page of this wiki.

You can also use the "FX Adjust" sliders to tweak the location of effects as needed.

## Eye Transform
> ![Eye Transform](https://user-images.githubusercontent.com/88918852/132161747-e6de6676-bbd6-4ce4-afb7-01d506c3c8c8.png)

The Eye Transform node group is simply used to change the direction of the model's eyes instead of eye bones. Funnily enough, a lack of eye bones is very unusual in a videogame. It is plugged into the "Vector" inputs of every image texture of the eye material, with the exception of MTLA textures which are attached to an FX Transform node in eyes.

## Alpha Combine
> ![Alpha Combine](https://user-images.githubusercontent.com/88918852/132162114-1da57f33-e915-4cc5-bbf0-244a401f6883.png)

Alpha textures are used to hide parts of a model to prevent clipping. Often more than one need to be used, and the Alpha Combine node group can combine up to three of these alpha textures. More can be combined if several Alpha Combine node groups are chained together.
