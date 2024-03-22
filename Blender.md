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
Custom characters or vehicles in the game require to have special animation set for all sort of actions. 
We created special tool inside Blender designed to simplify the whole process. This tool includes all character and vehicle animations and its job is to help you set up model rig and retarget all animations to your model. This tool also allow for easy exporting all animations required by the game.

# Requirements
-----------------
* Download **Blender 3.5.1**: Essential for Characters & Vehicles Animation.
  * Open [Blender Download Site](https://download.blender.org/release/Blender3.5/) and select blender-3.5.1-windows-x64.msi
  * Alternatively, Download Installer Directly [Blender 3.5.1 Installer](https://download.blender.org/release/Blender3.5/blender-3.5.1-windows-x64.msi)
* Download **TK2 Blender Character Tool** Required for Rig & Anim Export
  * Download latest version from [Hero Tool Releases Page](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/releases/tag/Blender-heroTool)

# Setup
-----------------
Blender Tool is in form of single .blend file located in WorkshopProject/BlenderTools

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/41f05219-76a6-4254-8e26-52524c3c1023)

Each Character and Vehicle require to have its own directory with .blend tool file (Create new directory and copy .blend tool inside).

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/864470b0-1395-4f22-b2fe-f861fc2a59aa)

Copy 3D source file for Character/Vehicle file inside directory

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/6e48ded7-c06c-4876-81e3-12091a4b46cf)

# Import 3D Model
-----------------
1. Open .blend file and **`Allow Excecution`** of python scripts in the project (this script is our Tool)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/863b42e4-f890-4dbf-89cf-df9a381ddafc)

2. Verify you see tool panel on right side of the screen

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/5ab010e2-f97c-4a5b-9a83-d894b275cdbc)

3. Import your 3D model

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/c65d2e42-d8b7-40b3-ac51-2ae46fd13b6e)


***
Next: [Generate](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/wiki/Generate)