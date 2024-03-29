
### Creating a Local Environment Assets Directory
---------------
You will use this directory to store all the assets you want to use in your custom track. Try to stay organized by creating sub-folders, so it will be easier for you to find target assets and update them if necessary.

1. **Navigate to the Assets directory.**
2. **Right-click and select Create New Directory.**
3. **Rename the Directory**: Give it your desired name.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/6d1c576c-4c64-42de-90bb-0330e015244a)

### The Karters 2 Original Environment Assets Directory
---------------
* In this directory, you will find all the environment assets that we used in our original race tracks. 

* _**These assets used in the scene won't be included in the package build, making the custom tracks' package sizes relatively small because the package doesn't need to include these assets inside.**_

* If you want to edit assets/textures, please first copy this asset to your Environment directory to ensure it will be included in your track build package. Copy single assets only so the package build size will be as low as possible.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/89ee37ae-6793-4005-b929-a94356f46880)

### Import or Create Track Environment
---------------

Special track editor tool is planned to be released before game launch, but until then you need to create the track and environment inside Unity Scene or import complete track directly into the scene if you created it in 3rd party tools like Blender.

1. Lets Start by creating directory where we will store all assets for our track. Import all your assets into this directory.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/9490e4a2-8888-463a-8865-0d3d41a2a2c1)

2. We can also use all assets from original game. These assets are already integrated in the game so they are not included in Mod package making the custom track mod package waay smaller. If you would like to create custom version of the texture from original game or custom prefab - please first copy this asset into your directory so it will be included in Mod package (and others will be able to see it)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/fd558d74-938c-4400-b475-67031cf42c55)

3. Drag environment to scene view or create new one from scratch. You don't need to have race track mesh, you can race on simple boxes, terrain or anything you want - your imagination is the limit. In near future you will be also able to use custom track editor to shape any track you can think of.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/2865b25c-de24-4d66-b953-1d23dbfcb05c)

---------------
# Environment Setup for the game
---------------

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


### Core Gameplay Testing
---------------

Setting Start position, Finish Line and proper colliders will allow you to make proper tests and balance gameplay in terms of shortcuts, roads, alternatives and other racing-gameplay related design specifics. When you are happy with the track design you can move to the final step : setting gameplay elements like Item Boxes, AI Road Paths & Alternatives, Road Blockers, Ramps and Boostpads. You can do this anytime, but it is best to have base track shape before putting much time into configuring race track with these elements.
