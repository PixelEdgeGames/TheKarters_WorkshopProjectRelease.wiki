# Introduction

Congratulations! Your vehicle is nearly ready for export.

# Removing Unused Meshes (Wheels & Suspension)

Before proceeding, we need to remove the wheel and suspension meshes from the model. In the game, wheels are dynamically created, while suspension is configured in Unity (you can check it [here](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/wiki/VehicleSuspension)).

Go to Edit Mode.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/6c795a9e-c4fd-44a0-b2a3-d193b9d36595)

Select target meshes by hovering the mouse and pressing 'L' on the keyboard.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/42cf2923-1244-4a4e-a295-6bae47057e72)

Press delete->Faces to delete the mesh. Repeat this process for the wheels and other suspension models.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/8e5c4cbf-c079-4d14-925f-065b6bde88cb)

When finished, go back to Object Mode.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/6405f679-4694-4a07-8499-ef6bdf005d32)

# Suspension Preview in Unity3D

Although we need to remove wheels and suspension before export, it's a good idea to use the complete model in Unity as a reference. This will help you reconstruct suspensions in Unity.

# Exporting

Press Ctrl+S to save the project before exporting. Now, click the 'Export Animations' button in the toolbar.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/9f49189c-ff13-493f-a947-2712a267f8a4)

After exporting, you should see your vehicle .fbx in the directory.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/b263999a-3358-426a-a49c-8d983931c17a)

And when you import the model into Unity and select the Animation tab, you should see a list of animations. You can preview them using the Play button or by moving time on the timeline.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/e2a2665d-6f81-41db-8e9e-bda457e732d9)

Congratulations! The vehicle is ready to be imported and integrated as a Mod. Please refer to the Unity Vehicle Modding documentation for steps on how to do that.

[Unity Vehicle Modding documentation](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/wiki/New-Vehicles)
