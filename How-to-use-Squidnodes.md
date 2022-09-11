# Basic Principles
The basic setup of the Squidnodes addon uses a main node group for almost everything, but also has the capacity to be combined with other node groups for effects like Transmission, Emission and others.

# Shaders

## Splatoon BSDF
> ![Splatoon BSDF](https://user-images.githubusercontent.com/88918852/189511560-53653ab6-8738-4043-a785-1e612c2fcd28.png)

The Splatoon BSDF the general use shader of Squidnodes. It includes all of the most common texture types for Splatoon models, and allows customisation and recoloring of textures. Essentially, it is used by importing the image textures for the model, setting the correct colour space for each one, and plugging them in where they should go.
The "Team Color" input is only used if a Team Color Texture is present, whereas the "Tint" input can be used to tint the entire material.
When using alpha textures, remember to change the material settings so they work correctly, either by using Alpha Clip or Alpha Blend.

## Transmission BSDF
> ![Transmission BSDF](https://user-images.githubusercontent.com/88918852/189511571-10aa6d95-bd2e-4774-a0b7-49bf1bab8cd0.png)

The Transmission BSDF provides both glassy and subsurface transmission in one node. To change between the two, drag the "Transmission Type" slider, with a value of 0 representing subsurface and 1 representing glassy transmission types respectively.

At times, subsurface type will be placed incorrectly. If this occurs, change the value of the "THC Invert" slider.

## Ink Splatter BSDF
> ![Ink Splatter BSDF](https://user-images.githubusercontent.com/88918852/189511614-95fced56-be77-42ce-9649-e3012cfb386d.png)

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
> ![Effect BSDF]((https://user-images.githubusercontent.com/88918852/189511602-7d24b5da-a182-4d5d-836c-d884c67fc79f.png)

The Effect BSDF is used to add shiny Fresnel-like highlights and other effects as seen particularly clearly on the Squid Sister's Dresses. A comparison of the dresses with and without the Effect BSDF applied is shown below:

![With Effects](https://user-images.githubusercontent.com/88918852/132159416-a6a8293a-63db-4408-af3e-8b832169a558.png) ![Without Effects](https://user-images.githubusercontent.com/88918852/132159535-6dc0baf2-0239-4ada-a961-1a0f4ad199e7.png)

If you don't want to tint the Effect BSDF's output, plug the HLT texture into the "HLT Tint" input along with the standard HLT input. The Effect BSDF almost always goes hand in hand with the FX Transform node group. For more info on how to use the Effect BSDF, go to the "Node Setups" page of this wiki.

## Emission BSDF
> ![Emission BSDF](https://user-images.githubusercontent.com/88918852/189511620-a6ea9e71-14b9-40cb-a6f5-d4d3a5a54db0.png)

The Emission BSDF creates "Glowy" areas on a model. Both intensity and color of emission can be controlled through this node, but keep in mind that some models use a different UV map for emission textures. For more info on this, see the "Node Setups" page of the Squidnodes wiki.

## Lightwarp BSDF
> ![Lightwarp BSDF](https://user-images.githubusercontent.com/88918852/189511632-5a08de21-8820-4732-b47c-ea27f93fc8e2.png)

The Lightwarp BSDF allows the use of RFT/Lightwarp textures on a model. Essentially, these are Fresnel textures, and the Lightwarp BSDF provides controls for the intensity of the effect. RFT textures are fairly uncommon on Splatoon models.

# Quick BSDFs

## QuickEyeball
> ![QuickEyeball](https://user-images.githubusercontent.com/88918852/189511663-7472c409-33ea-488d-9fce-f5ecfd09884d.png)

Eyes in Splatoon 2 use a different method of Team Color texturing than other models, so this node group facilitates recolouring eyes without excessive amounts of nodes outside the node groups. It also integrates eye movement into the same node.

This group is only used in Splatoon 2 Player Models, Non-Player Models and ones from Splatoon 3 use the standard Splatoon BSDF and Eye Transform node groups.

## QuickTeamcolor
> ![QuickTeamcolor](https://user-images.githubusercontent.com/88918852/189511675-e8d06cb0-a322-4a78-8b6d-07505da3aef2.png)

Splatoon Player Models use one set of textures for all eyebrows/mouths, no matter the gender/species of the model. This group has these textures embedded, so all you need to do is choose the colours and possibly edit the UV map.

This system is not used for Non-Player Models, whose mouths use their skin material and eyebrows use their hair material.

## QuickHair
> ![QuickHair](https://user-images.githubusercontent.com/88918852/189511682-7fcb611e-9e86-42ed-9b44-53585560f4ff.png)

Hair in Splatoon 3 uses a HLT effect within the spots on the ends. This node group allows this to work without needing to set up additional nodes to achieve the effect.

The HLT effect is not used for some Non-Player Models, they should use other node groups in conjunction with the Splatoon BSDF and other node groups to shade hair. Splatoon 2 models use the LegacyHair node group.

# Adjustments

## FX Transform
> ![FX Transform](https://user-images.githubusercontent.com/88918852/189511710-ff80162b-3414-41f5-8b10-8fedd62a169d.png)

FX Transform is a crucial node group, used in many models. It is responsible for many textures, most notably HLT textures. To use it, plug the node's "Vector" output into the "Vector" input of the applicable image texture/s, like so:

![FX Transform Setup](https://user-images.githubusercontent.com/88918852/132161354-200ed5c8-02b2-43cc-9892-d6d5abc65212.png)

The "Normal Map" input won't always be used or may be used by an MFK texture. Try using FX transform with and without the normal map connected to see what looks best. More info can be found on the "Node Setups" page of this wiki.

You can also use the "FX Adjust" sliders to tweak the location of effects as desired.

## Eye Transform
> ![Eye Transform](https://user-images.githubusercontent.com/88918852/189511771-7613fbec-78cf-4826-bb67-c062d5452610.png)

The Eye Transform node group is simply used to change the direction of the model's eyes instead of eye bones. Funnily enough, a lack of eye bones is very unusual in a videogame. It is plugged into the "Vector" inputs of every image texture of the eye material, with the exception of MTLA textures which are attached to an FX Transform node in eyes.

## Alpha Combine
> ![Alpha Combine](https://user-images.githubusercontent.com/88918852/189511777-b77e7abb-ca05-4842-be57-dccea901ba0f.png)

Alpha textures are used to hide parts of a model to prevent clipping. Often more than one need to be used, and the Alpha Combine node group can combine up to three of these alpha textures. More can be combined if several Alpha Combine node groups are chained together.

## Normal Fix
> ![Normal Fix](https://user-images.githubusercontent.com/88918852/189511764-47391fcb-e0ad-443f-9e4f-1fbefb6aac6d.png)

Sometimes, after exporting a model, the Normal maps will be broken in several ways, often making the entire model look shadowed or areas that are meant to look pushed out appearing recessed. Use this node to invert the required channels.

Hint: If the whole model looks shadowed, increase the Blue Invert slider to 1, and if the other issue occurs, invert the red and green channels.

# Legacy

## LegacyHair
> ![LegacyHair](https://user-images.githubusercontent.com/88918852/189511845-e42220f2-30fb-489c-8b61-daf93c65c0fe.png)

Splatoon 2 player models use a different hair system than Splatoon 3 models, and this node group is used for them.
