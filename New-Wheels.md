Prev: [New Vehicles](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/wiki/wiki)
***

# Introduction

In this guide, you'll learn how to add new skins to existing Wheels or create entirely new ones. The structured approach mirrors the game, where you choose a Wheel Type and then a Wheel Color for your modding project.

> **Wheel Type (e.g., Base Wheel)**
>> **Wheel Color (e.g., Base Wheel- Color Red)**

# Unity Project

### Creating a New Wheel Directory

1. **Navigate to Workshop Content Directory**: Access the Wheels section and find the '__Ctrl+D - New Wheel' directory.
2. **Duplicate Directory**: Select and duplicate it by pressing Ctrl+D.
3. **Rename Directory**: Rename the duplicated directory to your desired wheel's name, categorizing the wheel in the Main Menu.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/e968b07b-72c3-4f02-b00d-f9d70a030fa3)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/0881d7ed-00f2-4f6b-b52e-e71e460248e1)

### Creating a New Wheel Item

Drag & Drop the Wheel Core prefab onto the Scene.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/05afe091-c2a5-4c79-8686-f2b4f9a09151)

Insert the wheel 3D model inside the prefab and rename it to "YourName - GameplayPrefab".

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/21af28ba-fc96-44dd-95b7-e4f253c8b5bf)

Drag and Drop the wheel core into the Gameplay Prefab Base directory to create a prefab - select 'Prefab Variant'.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/b97dda92-0d91-4bb2-be42-39bc2d77a924)

Delete the object from the scene.

### Creating Initial Color Variant

Drag and drop the wheel gameplay prefab onto the scene and rename it to 'YourName - Visual Object'.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/c34253d9-b455-49d2-a553-87a22bb8fa4e)

Drag and Drop this object into the "__Ctrl+D - New COLOR" directory and choose 'Prefab Variant' to create the initial color variant for our wheel.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/33e41d3b-a652-45dd-af3e-05506b77891f)

Delete the object from the scene.

### Creating Wheel Color Variant

You can have multiple color variations for each Wheel.

1. **Duplicate '__Ctrl+D - New COLOR' Directory**: Use Ctrl+D for duplication.
2. **Rename Directory**: Assign an appropriate name.

Drag and drop the color prefab variant from the directory onto the scene.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/cef698f3-55f2-451f-a753-9827356b1909)

Add textures to your color variant directory, create a new material, assign textures to the material, and then drag and drop the material onto your wheel variant model on the scene.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/56c326fc-2567-4779-a980-3a661b79b0c7)

After assigning the new material, save it by replacing the variant in our directory - drag and drop the object back on the prefab in the directory to replace it. Choose Replace and then Prefab Variant if prompted.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/be2edf8a-8e03-4487-8b12-7f931aec286d)

Delete the object from the scene. Congratulations, you've created your first wheel color variant. Repeat the steps in this category to create additional color variants.

***
Next: [New Stickers](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/wiki/New-Stickers)
