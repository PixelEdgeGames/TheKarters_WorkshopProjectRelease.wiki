Prev: [Project Structure & Tools](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/wiki/Project-Structure)
***

# Topics
-----------------
* [Installation & Setup](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/wiki/Blender/#introduction)
  * Characters
    * [Character - Rigging](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/wiki/CharacterRigging)
    * [Character - Skinning](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/wiki/CharacterSkinning)
    * [Character - Face](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/wiki/CharacterFaceRig)
    * [Character - Export Animations](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/wiki/CharacterExportAnimations)
    * [Character - Custom Animations](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/wiki/CharacterCustomAnimations)
  * Vehicles
    * [Vehicle - Rigging](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/wiki/VehicleRigging)

# Introduction
-----------------
To incorporate custom characters or vehicles into the game, they must be equipped with a specific set of animations for various actions. 
A specialized tool within Blender has been developed to streamline this entire process. It encompasses all necessary animations for characters and vehicles, facilitating the setup of your model's rig and the retargeting of animations. Additionally, this tool simplifies the export of all animations required by the game.

# Requirements
-----------------
* **Blender 3.5.1** is essential for animating characters and vehicles:
  * Visit the [Blender Download Site](https://download.blender.org/release/Blender3.5/) and select blender-3.5.1-windows-x64.msi.
  * Alternatively, directly download the installer [Blender 3.5.1 Installer](https://download.blender.org/release/Blender3.5/blender-3.5.1-windows-x64.msi).
* The **TK2 Blender Character Tool** is necessary for rigging and animation exports:
  * Download the latest version from the [Hero Tool Releases Page](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/releases/tag/Blender-heroTool).

# Setup
-----------------
The Blender Tool is provided as a single .blend file located in WorkshopProject/BlenderTools.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/41f05219-76a6-4254-8e26-52524c3c1023)

Each character and vehicle must have its own directory containing the .blend tool file (create a new directory and copy the .blend tool inside).

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/864470b0 -1395-4f22-b2fe-f861fc2a59aa)

Place the 3D source file for the character or vehicle inside the directory.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/6e48ded7-c06c-4876-81e3-12091a4b46cf)

# Import 3D Model
-----------------
1. Open the .blend file and **`Allow Execution`** of Python scripts in the project (this script is our tool).

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/863b42e4-f890-4dbf-89cf-df9a381ddafc)

2. Ensure the tool panel is visible on the right side of the screen.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/5ab010e2-f97c-4a5b-9a83-d894b275cdbc)

3. Import your 3D model.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/c65d2e42-d8b7-40b3-ac51-2ae46fd13b6e)

3. Drag your 3D model outside Hierarchy.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/b1311da3-696d-4a5e-8cf3-a19ef637f415)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/d96c7af1-2b4a-4fe7-8102-a0c9e13f9989)
