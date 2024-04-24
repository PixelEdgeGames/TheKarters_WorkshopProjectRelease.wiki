# Introduction
---------

In this guide, you'll learn how to add new skins to existing characters or create entirely new ones. The process mirrors the game's structure, where you choose a Character Type, then a Character Outfit, and finally a Character Outfit Color.

> **Character Type (e.g., Mia Character)**
>> **Character Outfit (e.g., Mia Pharaoh Outfit)**
>>> **Character Outfit Color (e.g., Mia Pharaoh - Red)**

# Blender Project

A [Blender Tool](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/wiki/Blender) has been developed to streamline the animation creation and export process, automating it with a single click. Before integrating your character model into the project, it must be animated and exported for in-game use.

# Unity Project - Creating a New Character

1. **Navigate to Workshop Content Directory**: Go to the Characters section and locate the '__Ctrl+D - New Character' directory.
2. **Duplicate Directory**: Select the directory and duplicate it by pressing Ctrl+D.

![Character Directory](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/fa7d8e3c-843e-4e4b-8ec0-32ce0e29dbea)

3. **Rename Directory**: Rename the duplicated directory to your desired character's name, categorizing the character/outfit in the Main Menu.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/cdb5b078-6fe0-4162-86cb-35b0a60ab4d1)

### Initializing Exported Animations

1. **Copy [Blender Exported Animation Directories](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/wiki/Blender)** into the "__PUT_Blender_ANIM_Export_here" directory.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/5100c1bd-b93a-4ecd-a8cd-9540db065766)

Right-click on this directory and select 'Show in Explorer' to find the location of the target directory.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/c17e5db2-8efd-4796-b3b7-26cfe954ebda)

After copying the directories, the Unity directory should look like this:

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/c9fa048f-5a63-4417-aaf8-5db1ce6738aa)

2. **Initialize Animations**: Within the aforementioned directory, select the 'Workshop Char Anim Config' file and click 'Initialize From Directory' to setup all exported animations.

Note: You only need one set of exported animation files per character, not for each character outfit.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/c38ce5ad-6d10-4e9f-9ad8-8ba023b3613c)

Animation Clips should now be initialized in the Configuration data.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/88805e61-4f83-4af5-9395-009d60652666)

# Character Settings

In the Character Directory, you will find a settings object that allows you to set the character name and other properties. 

Please specify the Character Name. There is no need to alter the other properties; you may leave them at their default values.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/cb4159d7-c209-452a-8e20-053ef9905f68)

# Creating Outfit

You can create multiple outfit directories for a single character.

1. **Duplicate '__Ctrl+D - New OUTFIT' Directory**: Use Ctrl+D to duplicate this directory.
2. **Rename Directory**: Rename it with your desired outfit name to categorize the outfit in the Main Menu.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/3a04d2a6-e5a3-4276-9c77-a64fcbe5225c)

3. **Place 3D Model**: Insert the 3D model exported from Blender into the '3D Models' directory (only copy the .fbx Rigged Model, not the animation files).

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/8cba5065-420f-427a-81a3-70c147a473a5)
![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/a33f9722-e388-42c2-bf2a-08f9aababf29)

Drag and Drop the Character Outfit Core prefab onto the Scene.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/a166f28c-f62d-4724-b5c5-c99da5a023c3)

Insert your character outfit 3D model inside the Character core and rename it (it should appear with a small + icon).

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/4caa6610-642e-4440-a022-f3c2b004bf72)

Drag and drop the Gameplay Prefab from the scene into the 'Gameplay Prefab' directory and select 'Prefab Variant'.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/25b0099b-1903-4f17-bfe6-7d56170a0709)

Finally, remove the object from the scene - your outfit is now ready.

# Outfit Thumbnail Setup

Since each outfit and character may vary in size and shape, and they are displayed as icons in the game's Main Menu, it's crucial to ensure they fit correctly within the icon boundaries. This step is necessary only for outfits.

Select the outfit gameplay prefab and place it inside the 'In Front of Camera Positioner' object (1). Switch from Scene View to Game View to see the outfit's placement (2).

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/d3085864-58ec-4971-809e-0b5ea4a0033d)

If the outfit is not placed correctly in the frame, adjust its position and scale to better fit the icon.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/3ab14830-1533-4665-943f-4f94a804c6c6)

Press Ctrl+ S to save the scene. If outfit or skin icons appear misaligned after package generation, adjust the object's position and size within the 'In Front of Camera Positioner' and regenerate the package and thumbnails.

# Creating Initial Color Variant for Outfit

Place the Outfit Gameplay Prefab on the scene and rename it to end with ' - Color Object'.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/4ed869a6-f6c3-4f71-8edf-24fd2f9a9c81)

Drag and drop this object into the 'CTRL+D - NEW COLOR' directory and choose 'Prefab Variant' - this creates the initial color variant for the outfit.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/941247ab-5298-4b52-9ef8-8b718a5895d0)

Then, delete the object from the scene.

# Creating Color Variants for Outfits

1. **Duplicate '__Ctrl+D - New COLOR' Directory**: Use Ctrl+D for duplication.
2. **Rename Directory**: Assign an appropriate name.

Place the object from the newly created directory onto the scene.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/a00f1e14-70fa-4f26-a939-c7e54c5d9ab0)

Include textures in this color variant directory, create a material using these textures, and apply this material to your color variant object in the scene.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/adc1b15e-a0bb-4303-9fb2-94986aab8e8f)

Drag the character from the scene and drop it on top of the character outfit color variant object in the directory to replace it. Ensure you are replacing the correct object inside the Color Variant Directory.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/cd084458-be6f-4cbf-a30e-fb4912778d14)

Finally, remove the object from the scene. Repeat this process to create additional color variants as desired.
