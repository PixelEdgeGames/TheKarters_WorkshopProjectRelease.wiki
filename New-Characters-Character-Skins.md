# Introduction
---------

In this guide, you'll learn how to add new skins to existing characters or create entirely new ones. Just like in the game, where you choose a Character Type, then a Character Outfit, and finally a Character Outfit Color, this structured approach is mirrored in your modding project.

> **Character Type (e.g., Mia Character)**
>> **Character Outfit (e.g., Mia Pharaoh Outfit)**
>>> **Character Outfit Color (e.g., Mia Pharaoh - Red)**

# Blender Project

We've developed a special [Blender Tool](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/wiki/Blender) that streamlines this process, automating animation creation and export with a single click. Before integrating your character model into the project, it needs to be animated and exported for in-game use.


# Unity Project - Creating a New Character

1. **Navigate to Workshop Content Directory**: Access the Characters section and locate the '__Ctrl+D - New Character' directory.
2. **Duplicate Directory**: Select the directory and duplicate it by pressing Ctrl+D.

![Character Directory](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/fa7d8e3c-843e-4e4b-8ec0-32ce0e29dbea)

3. **Rename Directory**: Rename the duplicated directory with your desired character's name, which will categorize the character/outfit in the Main Menu.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/cdb5b078-6fe0-4162-86cb-35b0a60ab4d1)

### Initializing Exported Animations


1. **Copy [Blender Exported Animation Directories](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/wiki/Blender)**: 

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/5100c1bd-b93a-4ecd-a8cd-9540db065766)

Copy these directories from Blender Export into the "__PUT_Blender_ANIM_Export_here" directory.

You can Right Mouse Click on this directory and choose 'Show in Explorer' to find the location of the target directory

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/c17e5db2-8efd-4796-b3b7-26cfe954ebda)

After you copy the directories, In Unity the directory should look like this

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/c9fa048f-5a63-4417-aaf8-5db1ce6738aa)

2. **Initialize Animations**: Select the 'Workshop Char Anim Config' file within the directory mentioned above and click 'Initialize From Directory' to set up all exported animations.

Info: We don't need to replace animations exported from Blender with each of our character outfit - we need just one exported animation files set per character.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/c38ce5ad-6d10-4e9f-9ad8-8ba023b3613c)

You should see Animation fill the Configuration data 

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/88805e61-4f83-4af5-9395-009d60652666)

# Creating Outfit

You can create multiple outfit directories for a single character.

1. **Duplicate '__Ctrl+D - New OUTFIT' Directory**: Duplicate this directory using Ctrl+D.
2. **Rename Directory**: Rename it with the desired outfit name, which will categorize the outfit in the Main Menu.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/3a04d2a6-e5a3-4276-9c77-a64fcbe5225c)

3. **Place 3D Model**: Insert the 3D model exported from Blender into the '3D Models' directory (copy just .fbx Rigged Model, do not copy animation files, we dont need them).

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/8cba5065-420f-427a-81a3-70c147a473a5)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/a33f9722-e388-42c2-bf2a-08f9aababf29)

Drag and Drop Character Outfit Core prefab on Scene

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/a166f28c-f62d-4724-b5c5-c99da5a023c3)

Drag and Drop your character outfit 3D model inside the Character core and change its name (you should see your 3D model inside with small + icon)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/4caa6610-642e-4440-a022-f3c2b004bf72)

Drag and drop Gameplay Prefab from scene into 'Gameplay Prefab' directory and choose 'Prefab Variant'

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/25b0099b-1903-4f17-bfe6-7d56170a0709)

Delete object from scene - the outfit is ready.

# Outfit Thumbnail Setup

Each Outfit and each character can have different size and shape. In the game Main Menu we are displaying them as icons and that's why we need to ensure they will be placed correctly inside the icon boundaries. This step is only required for Outfits. 

Please select outfit gameplay prefab and drop it inside 'In Front of Camera Positioner' object (1)
Switch from Scene View to Game View to see how outfit is placed (2)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/d3085864-58ec-4971-809e-0b5ea4a0033d)

As you can see the outfit is not placed correctly in frame - lets fix that by chaning its position + we can also increase its scale so it will cover the icon better

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/3ab14830-1533-4665-943f-4f94a804c6c6)

press Ctrl+ S to Save Scene - that is all. If after package generation your outfit or skins will be positioned badly in icon, please modify the position and size of the object inside 'In Front of Camera Positioner' and regenerate package & thumbnails.

# Creating Initial Color Variant for Outfit

Drag and drop Outfit Gameplay Prefab on scene and change its name so it will end with ' - Color Object'

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/4ed869a6-f6c3-4f71-8edf-24fd2f9a9c81)

Drag and drop this object into 'CTRL+D - NEW COLOR' directory, and choose 'Prefab Variant' - this will create initial color variant for our outfit

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/941247ab-5298-4b52-9ef8-8b718a5895d0)

And that is all, delete object from scene.

# Creating Color Variants for Outfits


1. **Duplicate '__Ctrl+D - New COLOR' Directory**: Duplicate using Ctrl+D.
2. **Rename Directory**: Give it an appropriate name.
3. Drag and drop object that is inside newly created directory on scene

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/a00f1e14-70fa-4f26-a939-c7e54c5d9ab0)

Put textures inside this color variant directory, create material and assign textures in this material. Then drag and drop this material on your color variant object in scene

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/adc1b15e-a0bb-4303-9fb2-94986aab8e8f)

Drag character from scene and drop it on top of the character outfit color variant object in directory to replace it. Ensure you are replacing correct object inside Color Variant Directory

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/cd084458-be6f-4cbf-a30e-fb4912778d14)

And that is all - delete the object from scene. You  can create more color variants by repeating the process :)

