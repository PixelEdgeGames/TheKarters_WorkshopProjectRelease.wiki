Prev: [New Vehicles](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/wiki/wiki)
***

# Introduction

In this guide, you'll learn how to add new skins to existing Wheels or create entirely new ones. Just like in the game, where you choose a Wheel Type and then a Wheel Color, this structured approach is mirrored in your modding project.

> **Wheel Type (e.g., Base Wheel)**
>> **Wheel Color (e.g., Base Wheel- Color Red)**

# Unity Project

### Creating a New Wheel Directory

1. **Navigate to Workshop Content Directory**: Access the Wheels section and locate the '__Ctrl+D - New Wheel' directory.
2. **Duplicate Directory**: Select the directory and duplicate it by pressing Ctrl+D.
3. **Rename Directory**: Rename the duplicated directory with your desired wheel's name, which will categorize the wheel in the Main Menu.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/e968b07b-72c3-4f02-b00d-f9d70a030fa3)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/0881d7ed-00f2-4f6b-b52e-e71e460248e1)

### Creating a New Wheel Item

Drag & Drop Wheel Core prefab on Scene

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/05afe091-c2a5-4c79-8686-f2b4f9a09151)

Drag and drop wheel 3D model inside prefab and rename it to "YourName - GameplayPrefab"

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/21af28ba-fc96-44dd-95b7-e4f253c8b5bf)

Drag and Drop wheel core to Gameplay Prefab Base directory to create prefab - Select 'Prefab Variant' option

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/b97dda92-0d91-4bb2-be42-39bc2d77a924)

Delete object from scene


### Creating Initial Color Variant

Drag and drop wheel gameplay prefab on scene and rename it to 'YourName - Visual Object'

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/c34253d9-b455-49d2-a553-87a22bb8fa4e)

Now Drag and Drop this object into "__Ctrl+D - New COLOR" directory and choose 'Prefab Variant' to create initial color variant for our wheel.
This will create initial color variation for our wheel.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/33e41d3b-a652-45dd-af3e-05506b77891f)

Delete object from scene.

### Creating Wheel Color Variant

For each Wheel, you can have multiple color variations.

1. **Duplicate '__Ctrl+D - New COLOR' Directory**: Duplicate using Ctrl+D.
2. **Rename Directory**: Give it an appropriate name.

Drag and drop color prefab variant from directory on scene

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/cef698f3-55f2-451f-a753-9827356b1909)

Add textures to your color variant directory and create new material. Assign textures to material and then drag and drop material on your wheel variant model on scene.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/56c326fc-2567-4779-a980-3a661b79b0c7)

After assigning new material, we can save it by replacing the variant in our directory - drag and drop the object back on the prefab in the directory to replace it. (ensure you are replacing Color Variant) If you will see dialog then, Choose Replace and then Prefab Variant

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/be2edf8a-8e03-4487-8b12-7f931aec286d)

Delete object from scene. Congratulations you created your first wheel color variant. You can create next color variants by repeating steps in this category.


***
Next: [New Stickers](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/wiki/New-Stickers)