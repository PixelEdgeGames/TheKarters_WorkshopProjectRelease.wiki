# Introduction
-----------------

Adding stickers to a vehicle is quite straightforward. The game supports up to 10 sticker meshes placed on a vehicle. These sticker meshes are cut from the original vehicle model, and you can learn how to do it in the Blender Tool documentation. You can create sticker meshes in any 3D software (stickers do not require animations; raw 3D models with UV mapping are sufficient).

# Vehicle Gameplay Prefab Edit
-----------------

Drag and drop the vehicle gameplay prefab (ensure it is the gameplay prefab and not a color variation).

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/7664cde9-d892-42d8-91f7-78fb5064f527)

Unpack the Prefab by right-clicking -> Prefab -> Unpack.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/9fa25fc7-8ccd-4e90-aa5a-52c964d35cf0)

You should see that the model inside has a + icon.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/491d991f-6033-4e2e-9e31-098cabe017a7)

# Adding Sticker Meshes
-----------------

Drag and drop sticker meshes inside the StickersParent object.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/ffdce857-2f20-4f36-9709-8d09896d6451)

If your sticker 3D model contains multiple sticker meshes, please right-click -> Prefab -> Unpack, so we will be able to place each mesh in a separate sticker slot.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/f8de671f-3732-4916-b625-e46c9aa4a68d)

Drag and drop each sticker mesh into the target slot. In the game, you will be able to assign 2 stickers to a Single sticker (as a background sticker and front sticker) - so only one mesh per slot is enough.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/9c934f9e-c468-4f4f-a306-cc72ccbc79e2)

Place sticker meshes in slots numbering in order, moving from front to back, so in gameplay, during sticker selection, the camera will orbit smoothly from one sticker to another. It is not crucial but will enhance the experience.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/9c934f9e-c468-4f4f-a306-cc72ccbc79e2)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/f141f7e6-3257-4847-9bd0-c8feafee0108)

If you have 2 meshes in the same spot, one large and an additional mesh on top of it, please place the one that should be rendered first, before the sticker placed on top of it.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/fd1ee2f5-2143-43be-b5c8-31c8ec0febfb)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/8f61c3eb-139d-466d-9e15-e2cf2549e590)

Delete unused sticker objects.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/51080296-3932-4584-8d29-210cd48eaaff)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/f41b3f35-2623-4929-bef1-b70efe67f274)

# Sticker Attachment Parent
-----------------

By default, sticker meshes are attached to the vehicle body. If you have stickers placed on the engine, please change the attachment type to ENGINE. This change is required because the engine in the game is transformed into a flat surface where game items are mounted, so stickers need to be animated with the engine transformation as well.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/ef222a30-71ab-42f8-a658-deb7d9fdc8d9)

# Saving the Gameplay Prefab
-----------------

If you are satisfied with your sticker placement, you can save the vehicle gameplay prefab by selecting the Vehicle Gameplay Prefab directory and dragging the object onto the Original Gameplay Prefab. A dialog will appear; please choose -> Replace Anyway -> Prefab Variant.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/3db6297b-5a14-480f-af0e-8d59dc94fc80)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/65778755-f774-49a8-969e-89aab0453883)

Congratulations, you have added stickers to your vehicle! All color variants will automatically include these sticker meshes.
