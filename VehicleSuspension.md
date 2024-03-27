# Vehicle Modding
-----------------

See Vehicle Modding documentation to get base knowladge about vehicle modding and creating vehicle gameplay prefab
https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/wiki/New-Vehicles

# Introduction
-----------------

In workshop project you will find multiple pre-defined supsnesion systems that you can use in your gameplay vehicle.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/dea2a1a7-6b76-4a13-8ae9-d12a0b35d8c0)

You can WheelPoint_CenterPivot in hierarchy or directly select purple circle and move in in the scene to see how the suspension will behave when it will be attached to the wheel (and wheel will move up/down based on ground shape)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/cf43cbb2-c93a-4f8d-96fa-b2b8e36c5b28)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/05bd6621-3300-4a26-af59-43713636025f)

# Suspension Types
-----------------

Simple Suspension - frame with a V shape is attached to body and wheel origin. It will stretch and orient toward wheel

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/46bcda8a-5869-4561-aee9-62c116c8873f)

Suspension Main - it contains spring and moving element that will result in more dynamic suspension behaviour

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/86133e07-f086-44ae-93dd-09b635374c20)

Suspension Static - simillar to Main but the tip of suspension won't move.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/97cc018b-d00c-472d-ac8f-53508e62b3ae)

Suspension Middle Wheel - used for 3 wheel or 2 wheel vehicle. Suspension is attached on bothh sides of the wheel.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/8ccaa537-bee7-4528-a5fa-a6a6e3b62fcd)

# Suspension 3D Models edit
-----------------

You can duplicate suspension as new and new models or hide existing MeshRenderers. Ensure new models will be proper aligned with the original ones and it should work without issues.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/e6281db9-833d-4a0c-9626-cb375e04c42a)


# Adding suspension to Vehicle Gameplay Prefab
-----------------

Drag and drop vehicle gameplay prefab (ensure it is gameplay prefab and not color variation!)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/7664cde9-d892-42d8-91f7-78fb5064f527)

Unpack Prefab by right click -> Prefab -> Unpack

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/9fa25fc7-8ccd-4e90-aa5a-52c964d35cf0)

You should see that model inside has + icon inside

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/491d991f-6033-4e2e-9e31-098cabe017a7)

Drag and drop target suspension prefab into each of the suspension slot for vehicle. If your vehicle has only 3 or 2 wheels then add suspension only to Front-Left or Back-Left parent

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/10c60b1e-554a-4fbb-b9d7-43ff2b6b6235)

Select Suspension Setup Parent and click 'Set Suspension Wheels in Wheels Bones Positions' button. This will move suspension wheel points to target wheel bones.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/055cc39a-a437-44e5-bb2d-34175401182c)

Suspension Wheel positions will move to target positions but we need to manually move Suspension Origins for each suspension to target position. This suspension origin won't move and it is attached to the vehicle body all the time.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/0a5579f0-1e97-40f6-9842-7dfa4d2bd123)

Select 'BodyWheellFixedAttach' child object and move it closer to target wheel

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/8df25f26-da85-4ed1-9737-86abfe2ea876)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/8d42f1a6-264c-4b1b-8b34-9c582a7307f6)

Repeat this process for other suspensions

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/fae25b6d-c10a-48af-9fee-af855033adc7)

# Saving Gameplay Prefab
-----------------

If you are happy with your suspension you can save the vehicle gameplay prefab by choosing Vehicle Gameplay Prefab directory and dragging the object on Original Gameplay Prefab, dialog will appear, please choose -> Replace Anyway -> Prefab Variant

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/3db6297b-5a14-480f-af0e-8d59dc94fc80)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/65778755-f774-49a8-969e-89aab0453883)

Congratulations, you have added suspension system to your vehicle! All color variants will have these suspensions automatically.
