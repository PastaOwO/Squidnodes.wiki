# Node Setups

## Standard Materials
![Standard Material 1](https://user-images.githubusercontent.com/88918852/135979330-ab74796d-1469-4c4e-bbdd-8c0403f1b2d2.png)

## Skin Materials
![Skin Material 1](https://user-images.githubusercontent.com/88918852/135957142-e6f7c858-2cf1-440d-b769-d7e3fda037be.png)

_Skin Material_

![Skin Material 2](https://user-images.githubusercontent.com/88918852/135957429-b9cca08d-ca6b-4cb6-b4fb-5f6528dd1ecb.png)

_Eyelid Material_

Notes:
* The "Color" input in this case provides a way to tint/color the skin.
* If the Transmission effect is not showing, slide the "THC Invert" slider to the opposite position.
* Ensure that all materials on the body/eyelids are set to "Alpha Clip".

## Eye Materials
![Eye Material 1](https://user-images.githubusercontent.com/88918852/135958265-ed79dfdf-9e23-4d4e-983e-939169b052e6.png)

_Player Eye Material_

![Eye Material 2](https://user-images.githubusercontent.com/88918852/135958316-7c6ee989-6c45-490e-9464-c8cb158327c7.png)

_Callie/Marie Eye Material_

![Eye Material 3](https://user-images.githubusercontent.com/88918852/135958378-a4f788d8-c216-4b3b-be7b-e3879fed52e7.png)

_Marina/Pearl Eye Material_

Notes:
* The different types use three different highlight methods: Standard reflections, HLT textures, and Emission textures.

## Hair Materials
![Hair Material 1](https://user-images.githubusercontent.com/88918852/135976584-e469a613-7e3a-47ca-aab0-28ac34287a82.png)

_Standard Hair Material_

Notes:
* Some hair materials contain HLT textures or Lightwarp textures.
* If no RGH texture exists, set the "Roughness" input to 0.1.

## Eyebrow and Mouth Materials
![Teamcolor Material 1](https://user-images.githubusercontent.com/88918852/135977871-2338e094-f154-4b30-8037-fd2bace91cdc.png)

Notes:
* Most NPC models don't use this system, so it can be left out for them.

## Ink Materials
![Ink Material 1](https://user-images.githubusercontent.com/88918852/135978401-aef2ebd8-cf91-43eb-923b-19e81493f645.png)

_Standard Ink Material_

![Ink Material 2](https://user-images.githubusercontent.com/88918852/135978511-ef82c4cb-1b7c-4f98-bba0-d226d44881ca.png)

_Sanitised Ink Material_

![Ink Material 3](https://user-images.githubusercontent.com/88918852/135978705-8765075c-7d9b-451f-9a3d-83a5754dfcb7.png)

_Sparkly Ink Material_

Notes:
* When an ink material is being applied to a preexisiting model, ensure that the correct UV map is being used.
* The standard roughness for inky materials is 0.1, with the exception of Metallic/Sparkly ink.
* Ink materials should be set to Alpha Clip