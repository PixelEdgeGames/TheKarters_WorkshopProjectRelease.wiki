# Introduction
-----------------
To incorporate custom vehicles into the game, they must be equipped with a specific set of animations for various actions. 
A specialized tool within Blender has been developed to streamline this entire process. It encompasses all necessary animations for characters and vehicles, facilitating the setup of your model's rig and the retargeting of animations. Additionally, this tool simplifies the export of all animations required by the game.

# Requirements
-----------------
* **Blender 3.5.1** is essential for animating characters and vehicles:
  * Visit the [Blender Download Site](https://download.blender.org/release/Blender3.5/) and select blender-3.5.1-windows-x64.msi.
  * Alternatively, directly download the installer [Blender 3.5.1 Installer](https://download.blender.org/release/Blender3.5/blender-3.5.1-windows-x64.msi).

# Setup
-----------------
The **TK2 Blender Vehicle Tool** is necessary for rigging and animation exports.

The Blender Tool is provided as a single .blend file located in [Unity Tools SDK](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/releases) WorkshopProject/BlenderTools.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/c92293d7-23f3-423c-8778-85be450059de)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/27858ea3-a533-4070-af9e-cdcb0f5d5a6e)

Each vehicle must have its own directory containing the .blend tool file (create a new directory and copy the .blend tool inside).

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/1570771b-c8b7-48fd-b0bd-a7220b3fc67b)

Place the 3D source file for the vehicle inside the directory.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/6752846a-0449-46f9-988a-327a8a0fab47)

# Import 3D Model
-----------------
1. Open the .blend file and **`Allow Execution`** of Python scripts in the project (this script is our tool).

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/05c0686e-af31-41ca-9fd1-1e418dcd8513)

2. Ensure the tool panel is visible on the right side of the screen.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/79289522-d189-481f-8481-5400c6ae707c)

3. Import your 3D model.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/c65d2e42-d8b7-40b3-ac51-2ae46fd13b6e)

If model is rotated - you can fix it using rotation tools on the right

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/ea2ba4cb-188f-4b1a-8ae8-c6d2797dbc26)

# Model Alignment

In the project there is reference model that contains reference position of wheel and platform where the items are going to be mounted.
To align vehicle we need to focus on reference wheel - we will align it to our 3D model.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/310a5cde-c020-4c99-86cb-69b531b66af8)

We need to move Reference Armature to correctly Align it with out vehicle to match the reference wheel with our vehicle wheel.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/d82daf33-8cbf-4b77-aefc-876d9a94cc3b)

Select Armature on the right panel and move its position (using green arrow) to align the reference wheel with our model

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/a5777f92-450d-4e76-82e8-f02db8c40810)
