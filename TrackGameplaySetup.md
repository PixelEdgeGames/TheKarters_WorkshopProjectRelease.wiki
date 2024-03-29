# Introduction
------------------

On this page you will learn how to set boosters, item boxes, AI navigation points and more. The process is really easy so lets jump in

### Mod Track Data Object
---------------
This is the core object for creating and configuring your track to be playable in The Karters 2! It contains all tools and configurations for each step required by the game.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/cf36f3b3-e797-47dd-98b7-7616a4ad26a8)

1. **PTK_ModTrackData Track Configuration (Parent)**: Contains the PTK_ModTrackData script with track configuration settings like Loop Mode, etc.
2. **FinishLineBoundary**: This object is used to calculate if the player moved through the finish line.
3. **Start Positions**: Used to place start positions for the players before the race.
4. **Boostpads**: Used to place boost pads on the track (you can have different boost pads for each lap).
5. **ItemBoxes**: Used to place item boxes on the track.
6. **Lap Road Blockers**: You can place road blockers on shortcut entries for during the 1st, 2nd, or 3rd lap so players can enter the shortcut only after, for example, the 2nd lap.
7. **AI Trick Jump Triggers**: Used to force AI players to jump on this spot to make a trick jump. Placed usually on ramps and big slopes.
8. **Human Jump LONG time in Air Triggers**: These triggers are placed on really long jumps to inform the game that a character can perform a really long trick animation (2-3 seconds).
9. **Race Track Navigation Points**: Here you can configure AI race nav paths and points used for calculating race positions.
10. **Respawn Colliders**: Inside this object, you will place all colliders that will ensure that players stay within the boundaries of the track.
11. **Camera & PostProcessing**: Here you can configure camera post-process effects.
12. **Minimap**: Tools that allow you to generate a minimap image and minimap configuration for your track.
13. **Extra Colliders**: Parent object for additional colliders that are not part of the environment (like cubes with disabled MeshRenderer so we can't see them. Having them inside one parent makes them easier to find).

Extra Tool: **RoadPointsCreatorTool** - a tool used to easily create navigation points across the whole track.

### Track Base Settings
---------------

Select the PTK_ModTrackData object in the scene and view the settings in the inspector on the right.
   * **Track Is Looped**: Does the track loop, or is it only a long track with the start at the beginning and finish at the end, like a great wall-like environment?
   * **Intro Cam Direction**: By default, the intro camera moves from right to center. This option allows you to flip the direction to Left to Center. Use it if the intro camera is going through borders. Usually, this can happen for the 4th and 8th player start positions (index 3 and 7).

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/ee611598-8557-4292-85b7-2b86ad38c957)

### Start Positions
---------------

First of all you need to decide where the race should start and set start positions for all players. Using simple controls you can tweak distances between start positions, front and back start lines, orient them toward track direction and align them to the ground. Start positions have big impact on gameplay feel so try to set them precise on tack using controls (visible on right side of the screen).

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/9bc7ef1f-1af3-4b6a-9be1-758260f7c762)

1. Parent Position & Orientation - First of all select parent Start Positions object and move it to target position. Purple lines are presenting origin (with forward and right direction) so please transform the parent object to align it to the choosed track position;
2. Turn Direction - Choose if first turn that players need to perform is TURN LEFT or TURN RIGHT . This will determine start positions layout.
3. Look At Distance X/Z - each start position is oriented towards this point (big vertical cube visible in screen). Try to place it in the middle of the track using X control slider. Start position orientation is used to orient player before start towards best direction to drive.
4. Row Elements Seperation - You can change start positions seperation in single row. In right and forward direction, making the space between players bigger or smaller.
5. Front / Back Distance - you can select how far 2nd row of start positions will be behind front players. This seperation is good so players will be better distributed at the first seconds of the race start
6. Auto ALign Ground - each start position is automatically placed on ground (3D model need to have Collider (box,sphere) or MeshCollider inside) - this is required so players won't levitate before race start. Ground align will be performed every frame as long as checkbox is selected. Ground raycast is performed from StartPositions origin (purple lines origin) - ensure there is collider under the origin for elements to be placed correctly.
7. Placing start positions by hand - if you want to place start positions by hand you can disable script using checkbox below Transform. You need then manually press button to align start positions to ground every time you change start positions.

### Finish Line
---------------

* Position
  * Move this object to your target position
* Scale
  * Set the size of the finish line by chaning its scale. Lap will be counted only if player pass through visible box so ensure the finish line is a little below the race track and sides of finish line are wide enough to cover track width.
* Orientation
  * Orient it so it is facing forward (select the finish line, edit position, ensure you have local space selected, and see if the blue arrow is facing forward).

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/5013c807-7c07-4dd9-a100-9c40d54bd719)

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

### Core Gameplay Testing
---------------

Setting Start position, Finish Line and proper colliders will allow you to make proper tests and balance gameplay in terms of shortcuts, roads, alternatives and other racing-gameplay related design specifics. When you are happy with the track design you can move to the final step : setting gameplay elements like Item Boxes, AI Road Paths & Alternatives, Road Blockers, Ramps and Boostpads. You can do this anytime, but it is best to have base track shape before putting much time into configuring race track with these elements.
