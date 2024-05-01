# Introduction
-----------------
To integrate custom vehicles into the game, they must be exported with a specific set of animations for various actions. 
A specialized tool in Blender has been designed to simplify this process. It includes all necessary animations for vehicles, making it easier to set up your model's rig and retarget animations. This tool also streamlines the export of all vehicle animations needed by the game.

# Requirements
-----------------
* **Blender 3.5.1** is required for animating characters and vehicles:
  * Visit the [Blender Download Site](https://download.blender.org/release/Blender3.5/) and select `blender-3.5.1-windows-x64.msi`.
  * Alternatively, you can directly download the installer from [Blender 3.5.1 Installer](https://download.blender.org/release/Blender3.5/blender-3.5.1-windows-x64.msi).

# Setup
-----------------
The **TK2 Blender Vehicle Tool** is essential for rigging and exporting animations.

This Blender Tool is available as a single .blend file located in the [Unity Tools SDK](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/releases) under WorkshopProject/BlenderTools.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/c92293d7-23f3-423c-8778-85be450059de)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/27858ea3-a533-4070-af9e-cdcb0f5d5a6e)

Create a separate directory for each vehicle and place the .blend tool file inside.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/1570771b-c8b7-48fd-b0bd-a7220b3fc67b)

Then, store the 3D source file for the vehicle in this directory.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/6752846a-0449-46f9-988a-327a8a0fab47)

# Import 3D Model
-----------------
1. Open the .blend file and **`Allow Execution`** of Python scripts in the project.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/05c0686e-af31-41ca-9fd1-1e418dcd8513)

2. Make sure the tool panel is visible on the right side of the interface.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/79289522-d189-481f-8481-5400c6ae707c)

3. Import your 3D model.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/c65d2e42-d8b7-40b3-ac51-2ae46fd13b6e)

If the model appears rotated, adjust it using the rotation tools on the right. 

Adjust the vehicle size using the Scale parameters as well.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/ea2ba4cb-188f-4b1a-8ae8-c6d2797dbc26)

# Model Alignment
-----------------
The project includes a reference model that shows the positions of the steering wheel and mounting platform for items.

You will need to move your static mesh to align it correctly with Armature reference model. You need to match your vehicle steering wheel to the reference model steering wheel.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/d82daf33-8cbf-4b77-aefc-876d9a94cc3b)

Select the Armature in the right panel and adjust its position (using the green arrow) to align the reference steering wheel with your model.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/81284048-cd6b-4d6e-89c4-5e9f806125f3)

Now you can proceed to the next steps :)
