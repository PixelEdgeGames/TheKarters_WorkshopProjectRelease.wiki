# Introduction

While this step is optional, we highly recommend it.

This step is critical because the wheel, chair, and engine components are animated. Additionally, in the next step, you'll learn how to transform the engine into a mounting platform. This transformation is essential because mounted items are placed on the vehicle's rear (engine part), and we need to ensure this area can automatically convert into a flat platform.

# Elements Weight Painting

First, select the vehicle mesh and hide the reference model to ensure a clear view of our scene.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/c8c4e740-29da-4ae4-9999-93a31c6f5f98)

To select a bone, press Ctrl+Left Click on the desired bone.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/984fb6ed-7ac8-4dcd-8a07-ea86dbff6630)

The selected bone will turn cyan.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/ce374ecb-cae9-43dc-a7a0-e4d0728dc861)

Now, enter Mesh Mode.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/753a8e6e-3f50-4de1-9fb3-6cf9b8eafb9e)

Double-click 'A' to activate the Mesh Mode View.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/0ef95f2c-b8c2-4537-b361-9bc7d8460b18)

Next, select the target mesh. For example, for the steering wheel, hover your mouse over it and press L to select all related meshes. If multiple meshes should be assigned to a bone (as in the case of the engine, which has multiple parts), press the L button for each mesh component. Since we only have one mesh for the steering wheel, additional selection isn't necessary. The steering wheel should now look like this:

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/383893d0-acf8-49e7-9985-b3ce53741754)

Ensure you are in Draw Mode.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/57d83cde-27ee-4700-a871-077aac2a7239)

Press ALT, hold it, and then drag the left mouse button to apply the gradient tool, turning the entire wheel element red.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/32f33566-5453-4f6f-a569-5808bed3ec2b)

Double-press 'A' to deactivate mesh selection and then exit Mesh Mode.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/19697a55-3d26-4da3-a7d4-fb40f1aaa434)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/a97350e9-99bd-4846-8e65-74ab7b50049f)

Repeat these steps for the chair and engine. Start by selecting the chair bone (Ctrl+Left Click on the bone) and follow the same process.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/7817400f-132f-4a29-b301-807a2feba326)

Apply the same method for the engine bone. Choose the engine mesh, which should display a slight shaking to indicate the engine is operational.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/11a448d4-0025-4467-b0e6-c7a547000e78)

# Remove Weights from Body Bone

By default, the chair, steering wheel, and engine are linked to the Body bone. We need to remove the weights for these elements from this bone. Select the Body bone (the large box at the bottom), and you'll see that the entire vehicle appears red.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/7fa834c6-e6f3-4d20-ab9b-776c5d89d271)

Switch to subtract mode.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/5656ac4f-812d-4e8c-9b56-9f6348e16515)

Enable Mesh Mode.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/90dd5252-cf2b-4246-bf9f-7ad5b7305ebd)

Press 'L' to select all the meshes of the chair, steering wheel, and engine that were previously assigned to other bones.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/4e9783f1-4114-4d65-8347-e7172e0ae2c5)

With Subtract mode active, press ALT and left-click, then drag the mouse to turn these elements blue, indicating they are no longer affected by the Body Bone.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/27ac9c1c-3284-414c-8aef-8de01a876fec)

Deactivate the mode by double-pressing 'A' and exiting Mesh Mode.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/f0da6943-1367-43b7-819b-8a5b40e12ff8)

# Exit Weight Paint Mode

That concludes the process. The steering wheel, chair, and engine are now fully animated! You're ready to move on to the next step, which involves transforming the engine into a platform for mounting items.
