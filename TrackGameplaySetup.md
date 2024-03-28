# Introduction
------------------

On this page you will learn how to set boosters, item boxes, AI navigation points and more. The process is really easy so lets jump in

# Boostpads
------------------

Unique feature of the game is that for each lap there are different set of boostpads. Thanks to this idea each lap (especially in Time-Trial races) are a little different because player need to change its path to get the boost located in different position, and not drive exactly the same each lap.

In main Mod Track object you can find BoostPads parent with example boost-pad item and parent objects for 1st, 2nd and 3rd lap + option to have some boostpads visible all the time (like when you want to have boostpads on big ramp)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/6f8bdf3a-c9bf-4465-ae36-9ec30a80ad71)

Select the example boostpad and press 'Ctrl+Shift+F' to move this item to current camera location. You can also select boostpad and go to GameObject->Align With View. This will move the booster item to the current location making it easier to move it in scene from there.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/25c02581-bb9e-4a0a-969e-e82fb0aa5cb2)

Select object and press W - to show moving tool , press E to show orientation tool . You can also switch modes in top left editor corner. Using these tools move and orient Boostpad to target location

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/c1462109-319c-4ca6-ac7e-a1d09831238f)

Align the boostpad to ground collider using Align To Ground button in Inspecor. This tool with orientation and translation tool will help you to place boostpad in exact spot, just above the ground.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/a428266f-5439-4045-a6d5-2678d3c02af9)

Press Ctrl+D to create new boostpad or drag and drop it from project to target Lap nr

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/793d0b33-1597-4462-a3ea-3152b223f084)

Move it to different Lap if you want to. You can then place the boostpad in target location with help of transforming tools and Align To Ground button

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/125b058a-0afc-4404-bbed-e51c1388981c)


# Navigation Points - Main Road
------------------

This is important part before setting AI paths, ItemBoxes and other gameplay related elements. In this step we will place navigation points across whole track, so ensure your track won't change much because you will need to modify these points so they will be up-to-date with the track. 

These navigation points are used by AI paths and Race Position calculation algorithm. They will also help us to place item-boxes on race track in correct distances from finish line.

Select or create new Road Point Tool

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/3c043c7a-3c77-4f05-b564-dd10e73f041a)

Change Scene rendering type to 'Shaded Wireframe' this will help us to place points in best spots. You can switch it back to Shaded after points setup. This view will display your mesh triangles on top of the models.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/41fa21c8-5302-4ddf-84b8-37c8c793a2fb)

Press Create/Edit Source Points to start Creating Points

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/3664277d-4952-4bc3-80f2-5d898887ca60)

Use Right Mouse Button Hold to navigate camera
Use Left Mouse Click to raycast collider and create point in raycasted point (Mesh need MeshCollider/Collider for raycast success)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/37705b0e-3f8f-420c-a25b-7317eb208dd1)

Continue creating points - start after finish line / after start positions, and continue creating points on Main Road up to the back of finish line (starting and ending on finish line is not required, but points should create loop for looped track)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/adfd1a82-65cb-443f-9791-14de657dd06c)

You can Stop Creating Points and improve points location,add new one by ctrl+d or delete them by hand in the Hierarchy. You can continue placing points by pressing 'Create/Edit Source Points' again.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/4c172a16-da7f-4c5a-9113-66dffc40d594)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/3d59b5f9-ea6e-4558-b360-971dbe706507)

Always try to place points in the middle of the road path that player can drive. If you have 2 possible sides because something is blocking road - choose one of the side. These points will be used by AI so we need to ensure they will be able to drive on this line without issues. 

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/f7cd7f73-455f-425c-854c-a94948f7caca)

Place points only on Main Road up to finish line. We will work on alternatives later

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/98f2f76a-bcd7-4d6a-8879-544ebeed88f3)
![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/7fc12a27-0cbf-43ae-ac10-b14fff2b5539)

When you finished creting main road - click stop editing button and rename RoadPointTool to RoadPointTool - Main Road or any other name indicating that this is main road.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/1f5e1358-b617-42a2-b124-6a9b05dfc86e)

# Navigation Points - Alternative Roads
------------------

Alternative roads are the track segment that will give you alternative road or act as shortcut. These alternative roads can be blocked by obstacles and these alternative roads are used to create alternative paths for AI. Create points for alternative roads that are longer than just a few meters. 

If you have side road that goes next to the main road - this is alternative road. If you have obstacle in the middle of road, don't create alternative road segment, just choose left or right side (it doesnt make sense to create alternative road for very short - side only alternative). Good idea is to create alternative road if the segment will have at least 20+ meters

These segment points are not connected to Main Road - we need to place points just in the segment.

Drag and drop new Road Points Path tool and rename it like 'RoadPathPoints - Segment 2) (in scene this is actually 2nd segment counting for finish line). Segment numbering is important for future steps for easily know which segments are used for AI

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/3c043c7a-3c77-4f05-b564-dd10e73f041a)

Click Create/Edit Source Points button and start creating points for the segment. Start from segment begining and finish at its end.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/caed5fae-7860-4a42-910a-6f5ecd782d71)

We have created 2nd segment, so now we will create new Road Points for Segment 1 as well. Please Drag and drop Road Points Tool for 2nd segment and rename it

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/3bd27dc1-3427-4518-8f9b-92cd0a69f877)

Even tho Segment Starts in Point A, we begin to create points a little eariel from Point B - the reason is that to enter the segment we need to use the jump platform before. To make it easier for AI to align correctly and use the ramp to enter the segment, we created the segment before the ramp - so AI can drive on the ramp and enter the segment road.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/59af0352-2536-4f75-bd8a-2d7655049776)

So for example track we created Single Main Road, and 2 segments

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/5a8b62bf-0140-42c4-9d74-0e61f7c40694)

# Navigation Tracks - Using Road Points
------------------

Now we will construct AI navigation paths using generated road points.

Select Road Points for Main Road (1) and press Generate Road Path (2) - this will generate road path object inside. Please move this object to Road Track NavPoints Generator - MainRoad parent

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/20899b79-6681-4c46-afb8-77b82ca31ec4)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/697d01de-b717-4493-8fbf-2099cc6096d5)

