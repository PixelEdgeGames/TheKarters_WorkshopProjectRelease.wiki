# Edit Rig

After importing and initial preparation of your model, it's time to adjust the rig to the proportions of your kart.

First, please click the "Edit Rig" button to enter Edit Rig mode.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/f4832594-20d2-4720-a666-3d68b62d8280)

## Basic Rig Setup

The first and most important bone is the bone called "Body". This bone is responsible for moving the kart model as a whole and is the starting point for all animations. If you haven't done this before, you can enable `ReferenceModel` or `ExampleCharacter` in the Outliner - they can help you with positioning the main bone correctly.

![obraz](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/79153211/33db57a2-08a4-493b-b0cd-9a14ce0d2d2e)

If you see that the reference model does not match the layout of your kart, or the character doesn't sit in it correctly - don't worry. Select the "Body" bone and move it until the `ExampleCharacter` fits as best as possible - hands should be on the steering wheel, and whole character should be sitting in the seat.

![obraz](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/79153211/9944e97f-57ed-4854-82f3-d0200291037e)

## Setup Wheels Origins

In this step, we will position the rig wheels in the designated spots on our vehicle. We only need the origin positions of the wheels. Please disregard the difference in wheel size compared to your desired vehicle wheels. Wheel sizes are configured within the Unity project, and Blender wheel sizes do not impact the final game.

Before

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/ca693579-3214-4751-bd0a-2f30d406fe93)

After - ensure the inner side of the wheel is correctly positioned in both the top and side views.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/3904cf7b-dee3-499e-96f2-fe2755d27c84)

### Duplicate this wheel transform to the opposite side

Once the wheel is aligned, you can either set the opposite wheel the same way, or select this wheel and press Ctrl+C followed by Ctrl+Shift+V to automatically align the opposite wheel in the same manner.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/ea6531de-d8c2-4c6c-8b03-bf5cb20d5540)

Remember, you can use these views to achieve even more precise wheel alignment.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/320f3a12-527f-40f7-bea1-4a4c7947cff5)

Now let's repeat this process for the rear wheels to ensure all four wheels are properly configured!

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/7a81be74-0c6e-4088-89ab-bf3ca46cdf74)

## Snap To Ground

Remember that if for some reason your wheels are not positioned as you would expect, you can always help yourself with the "Snap to Ground" tool, available in the panel on the right side of the 3D view. As mentioned before - the Z-axis position and size of the wheels in blender do not matter, but the proper wheel positioning can help you visualize at this stage what your complete kart will look like in the game. Using the "Snap to Ground" tool will automatically snap the currently selected wheel to the ground level.

![obraz](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/79153211/db70def4-6984-457e-93cd-e14f58e8d8ae)

## Set Seat Bone

This bone isn't very important, so you can safely skip this step. However, if you wanted to adjust the seat position in your kart using the rig, you can use the "Seat" bone for that purpose.

Click on the seat bone wireframe to select it.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/b036ec4a-f9d7-4625-91f8-70bef1bd2557)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/0653f82e-ccd5-4f59-9f53-c21e1593d27b)

We need to ensure it aligns with our vehicle's chair as depicted below. Check alignment from all perspectives (front, top, side).

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/baa76ffc-6430-4ecc-9b5e-e61a37368cb4)

## Set Steering Wheel Bone

We also need to align the steering wheel bone in our vehicle. Please click on the line representing the steering wheel to select the bone:

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/675daf60-b406-4029-9515-3a4a0bc147ba)

Ensure it is correctly positioned on our steering wheel.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/93360508-0681-496c-8ecb-083097e6a8dc)

## Set Engine Bone

This step can also be safely skipped. However, if your model has an engine, you can use a special bone that will be responsible for animating this element.

Click on this box line to select the engine bone. 

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/ca7d49e8-639d-4300-9e89-55d6682d1446)

Then, align it precisely where the vehicle's engine is supposed to be.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/f248449f-6caf-47ae-acd4-8192573ecc22)

## Set Boost Fire Origin Bones

In addition to the standard yellow bones responsible for animating corresponding elements of the kart, the tool contains two additional, orange ones. These bones are not responsible for the deformation of the model, but they also have their use. Their positioning is responsible for the effect of smoke and fire coming out of the exhaust pipes in the game. Their position indicates where the smoke will come from, and the arrow indicates the direction it will go.

Select each arrow to accurately position the Fire VFX origin. The direction of the arrow indicates the direction of the flames.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/8c73661e-1102-4e77-b273-c163bc24fc63)

You can press Ctrl+C followed by Ctrl+Shift+V to automatically configure the second VFX bone.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/38c71c4b-e535-4603-a9a0-3ae887a691e7)

# Generate Rig

After setting up the bones, press the 'Generate Rig' button to complete the rig.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/a0acb5d2-bc7a-4164-b28a-cabe67ba6bd2)

# Run Auto Skinning

Select your vehicle model and press Auto Skin

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/e2eb27e5-9a0c-4cca-8fcb-41609a16850c)

Success message should appear at the bottom

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/27e96f5b-ab6f-44c8-bea7-36c5daf3ff2a)

Congratulations! This step is complete!


