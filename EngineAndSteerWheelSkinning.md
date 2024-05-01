# Introduction

This step is optional but higly recommented to process.

This step is important because of the fact that wheel, chair and engine are animated. In addition in the next step you will learn how to transform engine into mounting platform. It is important because the mounted items are placed on back side of the vehicle (engine part) and we need to ensure this back will automatically transform into a flat platform.

# Elements Weight Painting

Select Vehicle mesh and hide the reference model so we will have clear view in our scene

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/c8c4e740-29da-4ae4-9999-93a31c6f5f98)

Select Bone by pressing Ctrl+Left Click on target bone

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/984fb6ed-7ac8-4dcd-8a07-ea86dbff6630)

It should turn cyan

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/ce374ecb-cae9-43dc-a7a0-e4d0728dc861)

Select Mesh Mode

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/753a8e6e-3f50-4de1-9fb3-6cf9b8eafb9e)

and double click 'A' to enter Mesh Mode View

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/0ef95f2c-b8c2-4537-b361-9bc7d8460b18)

Select target mesh - in this example steering wheel. Hover the mouse over steering wheel and press L to select related meshes.
If multiple meshes should be assigned to bone (for example engine has multiple parts) - press press L button on each of the mesh elements.
For steering wheel we have only one mesh so we don't need to do that. Steering wheel should look like this

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/383893d0-acf8-49e7-9985-b3ce53741754)

Ensure you are in Draw Mode

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/57d83cde-27ee-4700-a871-077aac2a7239)

Press ALT and hold and drag left mouse button to use gradient tool and turn the whole wheel element red.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/32f33566-5453-4f6f-a569-5808bed3ec2b)

DOUBLE-PRESS-A to disable mesh selection and then Disable Mesh Mode.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/19697a55-3d26-4da3-a7d4-fb40f1aaa434)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/a97350e9-99bd-4846-8e65-74ab7b50049f)

Repeat the same process for Chair and engine. Select Chair bone (ctrl+left click on bone) and repeat the steps. 

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/7817400f-132f-4a29-b301-807a2feba326)

Do the same for engine bone - Select the engine mesh that should have idle engine animation (small shaking that indicates that engine is working)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/11a448d4-0025-4467-b0e6-c7a547000e78)

# Remove Weights from Body bone

Chair, Steering wheel and engine by default are assigned to Body bone. We need to substract weights for these elements from this bone.
Select Body bone (the big box at the bottom). As you can see the whole vehicle is red.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/7fa834c6-e6f3-4d20-ab9b-776c5d89d271)

Change mode to subtract

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/5656ac4f-812d-4e8c-9b56-9f6348e16515)

Select and Enable Mesh Mode

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/90dd5252-cf2b-4246-bf9f-7ad5b7305ebd)

Now by pressing L - lets select all chair, steering wheel and engine meshes that we assigned to other bones before

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/4e9783f1-4114-4d65-8347-e7172e0ae2c5)

With Subtract mode enabled, we can now press ALT and Left Mouse Click and drag the mouse to turn these elements Blue (indicating the elements are no longer affected by Body Bone)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/27ac9c1c-3284-414c-8aef-8de01a876fec)

Disable mode by DOUBLE-PRESS-A and deselecing Mesh Mode

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/f0da6943-1367-43b7-819b-8a5b40e12ff8)

# Exit Weight Paint mode

That's all - the steering wheel, chair and engine are now animated! You can proceed to next step which is transforming engine into platform where items are going to be mounted.