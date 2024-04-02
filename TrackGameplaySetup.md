# Introduction
------------------

On this page, you will learn how to configure boosters, item boxes, AI navigation points, and more. The process is straightforward, so let's dive in.

### Mod Track Data Object
---------------
This object is pivotal for creating and setting up your track to be playable in The Karters 2! It encompasses all necessary tools and configurations for each step required by the game.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/cf36f3b3-e797-47dd-98b7-7616a4ad26a8)

1. **PTK_ModTrackData Track Configuration (Parent)**: Houses the PTK_ModTrackData script, encompassing track configuration settings such as Loop Mode, etc.
2. **FinishLineBoundary**: Utilized to ascertain if the player has crossed the finish line.
3. **Start Positions**: Used to assign start positions for players before the commencement of the race.
4. **Boostpads**: Used for placing boost pads on the track (distinct boost pads can be set for each lap).
5. **ItemBoxes**: Used for placing item boxes on the track.
6. **Lap Road Blockers**: Enables the placement of road blockers at shortcut entrances during the 1st, 2nd, or 3rd lap, allowing players to access shortcuts only after a specific lap, for example, after the 2nd lap.
7. **AI Trick Jump Triggers**: Forces AI players to perform a trick jump at this location. Typically placed on ramps and significant slopes.
8. **Human Jump LONG time in Air Triggers**: Positioned on exceptionally long jumps to notify the game that a character can execute a prolonged trick animation (2-3 seconds).
9. **Race Track Navigation Points**: This is where you can set up AI race navigation paths and points for calculating race positions.
10. **Respawn Colliders**: This object contains all colliders designed to ensure players remain within the track's boundaries.
11. **Camera & PostProcessing**: Here, you can adjust camera post-process effects.
12. **Minimap**: Provides tools for generating a minimap image and configuring the minimap for your track.
13. **Extra Colliders**: A parent object for additional colliders not part of the environment (like invisible cubes), organized for easy location.

Extra Tool: **RoadPointsCreatorTool** - A tool for easily creating navigation points across the entire track.

### Track Base Settings
---------------

Select the PTK_ModTrackData object in the scene to access settings in the inspector on the right.
   * **Track Is Looped**: Determines whether the track loops or if it is a long track with the start at the beginning and the finish at the end, akin to a vast wall-like environment.
   * **Intro Cam Direction**: The default movement of the intro camera is from right to center. This setting allows you to reverse the direction to Left to Center, useful if the intro camera intersects with borders, often occurring for the 4th and 8th player start positions (index 3 and 7).

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/ee611598-8557-4292-85b7-2b86ad38c957)

### Start Positions
---------------

Initially, you need to decide the race's starting point and establish start positions for all players. With simple controls, you can modify the distances between start positions, the front and back start lines, orient them towards the track direction, and align them with the ground. The placement of start positions significantly affects the gameplay experience, so it's crucial to position them accurately on the track using the controls displayed on the right side of the screen.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/9bc7ef1f-1af3-4b6a-9be1-758260f7c762)

1. Parent Position & Orientation - Initially, select the parent Start Positions object and move it to the desired position. The purple lines represent the origin (with forward and right direction); therefore, adjust the parent object to align with the selected track position.
2. Turn Direction - Decide whether the first turn for players is to TURN LEFT or TURN RIGHT. This choice will influence the layout of the start positions.
3. Look At Distance X/Z - Each start position faces a point (a large vertical cube visible on the screen). Aim to position it at the center of the track using the X control slider. The orientation of the start position prepares players to face the optimal driving direction at the start.
4. Row Elements Separation - Adjust the separation of start positions within a single row, to the right or forward, to increase or decrease the space between players.
5. Front / Back Distance - Determine how far behind the front players the second row of start positions will be. This separation helps distribute players more effectively at the race's start.
6. Auto Align Ground - Each start position is automatically placed on the ground (3D models require a Collider (box, sphere) or MeshCollider) to prevent players from levitating before the race starts. Ground alignment is conducted every frame as long as the checkbox is selected. A ground raycast originates from the StartPositions origin (purple lines origin); ensure a collider is positioned under the origin for correct element placement.
7. Manually Placing Start Positions - If you prefer to place start positions manually, you can disable the script by unchecking the checkbox below Transform. Then, manually press the button to align start positions to the ground each time their positions are adjusted.

### Finish Line
---------------

* Position
  * Relocate this object to the desired position.
* Scale
  * Determine the finish line's size by adjusting its scale. A lap is only counted if a player passes through the visible box, so ensure the finish line is slightly below the race track and that its sides are sufficiently wide to span the track's width.
* Orientation
  * Align it so that it faces forward (select the finish line, edit its position, ensure local space is selected, and confirm the blue arrow points forward).

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/5013c807-7c07-4dd9-a100-9c40d54bd719)

# Boostpads
------------------

A unique feature of the game is that each lap has a different set of boostpads. This design ensures that each lap (especially in Time-Trial races) varies slightly as players must alter their path to acquire the boost located in a different position, avoiding repetition each lap.

In the main Mod Track object, you'll find the BoostPads parent with an example boost-pad item and parent objects for the 1st, 2nd, and 3rd lap, plus an option to keep some boostpads visible at all times (such as on a large ramp).

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/6f8bdf3a-c9bf-4465-ae36-9ec30a80ad71)

Select the example boostpad and press 'Ctrl+Shift+F' to move this item to the current camera location. Alternatively, select the boostpad and navigate to GameObject->Align With View to move the booster item to your current location, simplifying its repositioning in the scene.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/25c02581-bb9e-4a0a-969e-e82fb0aa5cb2)

Select the object and press W to display the moving tool, or press E to show the orientation tool. These tools, accessible in the top left editor corner, assist in moving and orienting the Boostpad to the intended location.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/c1462109-319c-4ca6-ac7e-a1d09831238f)

Align the boostpad to the ground collider using the Align To Ground button in the Inspector. This, combined with the orientation and translation tools, aids in precisely placing the boostpad just above the ground.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/a428266f-5439-4045-a6d5-2678d3c02af9)

Press Ctrl+D to create a new boostpad or drag and drop it from the project to the target Lap number.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/793d0b33-1597-4462-a3ea-3152b223f084)

You can move it to a different Lap if desired. Then, with the help of transforming tools and the Align To Ground button, place the boostpad in the intended location.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/125b058a-0afc-4404-bbed-e51c1388981c)

### Core Gameplay Testing
---------------

Setting the Start position, Finish Line, and proper colliders enables proper testing and gameplay balancing in terms of shortcuts, roads, alternatives, and other race-gameplay-related design aspects. Once satisfied with the track design, proceed to the final step: setting gameplay elements like Item Boxes, AI Road Paths & Alternatives, Road Blockers, Ramps, and Boostpads. While this can be done at any time, it's best to finalize the base track shape before extensively configuring the race track with these elements.
