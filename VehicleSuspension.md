# Vehicle Modding
-----------------

See the Vehicle Modding documentation for foundational knowledge about vehicle modding and creating a vehicle gameplay prefab:
https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/wiki/New-Vehicles

# Introduction
-----------------

In the workshop project, you will find multiple predefined suspension systems that you can use in your gameplay vehicle.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/dea2a1a7-6b76-4a13-8ae9-d12a0b35d8c0)

You can use WheelPoint_CenterPivot in the hierarchy or directly select the purple circle and move it in the scene to observe how the suspension will behave when attached to the wheel (and how the wheel will move up/down based on the ground shape).

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/cf43cbb2-c93a-4f8d-96fa-b2b8e36c5b28)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/05bd6621-3300-4a26-af59-43713636025f)

# Suspension Types
-----------------

Simple Suspension - A frame with a V shape is attached to the body and wheel origin. It will stretch and orient toward the wheel.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/46bcda8a-5869-4561-aee9-62c116c8873f)

Suspension Main - Contains a spring and a moving element that results in a more dynamic suspension behavior.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/86133e07-f086-44ae-93dd-09b635374c20)

Suspension Static - Similar to Main but the tip of the suspension won't move.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/97cc018b-d00c-472d-ac8f-53508e62b3ae)

Suspension Middle Wheel - Used for 3-wheel or 2-wheel vehicles. The suspension is attached on both sides of the wheel.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/8ccaa537-bee7-4528-a5fa-a6a6e3b62fcd)

# Suspension 3D Models Edit
-----------------

You can duplicate the suspension as new models or hide existing MeshRenderers. Ensure the new models are properly aligned with the originals, and they should work without issues.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/e6281db9-833d-4a0c-9626-cb375e04c42a)


# Adding Suspension to Vehicle Gameplay Prefab
-----------------

Drag and drop the vehicle gameplay prefab (ensure it is the gameplay prefab and not a color variation).

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/7664cde9-d892-42d8-91f7-78fb5064f527)

Unpack the Prefab by right-clicking -> Prefab -> Unpack.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/9fa25fc7-8ccd-4e90-aa5a-52c964d35cf0)

You should see that the model inside has a + icon.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/491d991f-6033-4e2e-9e31-098cabe017a7)

Drag and drop the target suspension prefab into each of the suspension slots for the vehicle. If your vehicle has only 3 or 2 wheels, then add suspension only to the Front-Left or Back-Left parent.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/10c60b1e-554a-4fbb-b9d7-43ff2b6b6235)

Select the Suspension Setup Parent and click the 'Set Suspension Wheels in Wheels Bones Positions' button. This will move the suspension wheel points to the target wheel bones.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/055cc39a-a437-44e5-bb2d-34175401182c)

Suspension Wheel positions will move to the target positions, but we need to manually move the Suspension Origins for each suspension to the target position. These suspension origins won't move and are attached to the vehicle body all the time.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/0a5579f0-1e97-40f6-9842-7dfa4d2bd123)

Select the 'BodyWheelFixedAttach' child object and move it closer to the target wheel.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/8df25f26-da85-4ed1-9737-86abfe2ea876)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/8d42f1a6-264c-4b1b-8b34-9c582a7307f6)

Repeat this process for the other suspensions.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/fae25b6d-c10a-48af-9fee-af855033adc7)

# Saving the Gameplay Prefab
-----------------

If you are satisfied with your suspension, you can save the vehicle gameplay prefab by selecting the Vehicle Gameplay Prefab directory and dragging the object onto the Original Gameplay Prefab. A dialog will appear; please choose -> Replace Anyway -> Prefab Variant.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/3db6297b-5a14-480f-af0e-8d59dc94fc80)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/65778755-f774-49a8-969e-89aab0453883)

Congratulations, you have added a suspension system to your vehicle! All color variants will automatically include these suspensions.
