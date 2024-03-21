Prev: [Project Structure & Tools](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/wiki/Project-Structure)
***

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

Copy source Character/Vehicle file inside directory

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/6e48ded7-c06c-4876-81e3-12091a4b46cf)

# Custom Characters - Import
-----------------
1. Open .blend file and **`Allow Excecution`** of python scripts in the project (this script is our Tool)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/863b42e4-f890-4dbf-89cf-df9a381ddafc)

2. Verify you see tool panel on right side of the screen

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/5ab010e2-f97c-4a5b-9a83-d894b275cdbc)

3. Import your 3D model

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/c65d2e42-d8b7-40b3-ac51-2ae46fd13b6e)


# Custom Characters - Edit Rig
-----------------
Each character has different proportions and sizes. 
In this tool you will map the default game skeleton to your custom characters. You need to move the head/body/arms/legs bones in correct positions.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/32354e16-6324-4f19-a802-317b7788a2f9)

1. Select 'Armature' in top right Scene Collection view **( This is required before clicking EDIT RIG button !!)**

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/bbf1693d-dca5-436c-b907-35bb1e0ecbb3)


2. Enter Rig Menu - Click 'EDIT RIG' button

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/be0dd85a-68f2-41be-9729-a68ff20280a1)

2. Hide Example Kart and Character

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/82ef3908-399f-4bc6-b193-86dcd1451433)

3. Navigation
 * Camera Navigation:
   * Middle Mouse Button Push - rotate around object
   * Mouse Scroll - zoom in / zoom out
   * Shift + Middle Mouse Button - move camera left/right up/down
 * Bones Selection
   * Left Mouse Click - select bone
   * Left Mouse Down and move- select multiple bones
 * View Navigation
   * Click X/Y/Z buttons for front/side/top aligned view. Rig should be aligned from all these sides for best results

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/4e40b9ec-344c-4bbc-998a-c95dd749024b)

4. Selecting Bons - Left Mouse Click 
5. Selecting Multiple Bones - Hold Shift & Click or Press Left Mouse button
5. Selecting Multiple Bones - Marking Multiple Bones using C shortcut
   1. Press C to open selection tool. 
   2. Press and hold Left Mouse button to select multiple bones
   3. Press ENTER to approve selection
   4. Rotate camera to verify you selected all bones that you want to transform (sometimes you may miss some hand fingers). Press C to start selecting again.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/a360af57-16b6-4046-bdc2-f64aaae2fb8e)

5. Transforming Bones - Press and hold small white circle to move bones

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/8af58595-3f8b-43ec-812a-7722b735ab62)


***
Next: [Generate](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/wiki/Generate)