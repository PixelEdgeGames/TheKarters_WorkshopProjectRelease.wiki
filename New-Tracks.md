Prev: [New Voice-Overs](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/wiki/New-Voice-Overs)
***

This page explains how to import or create a custom track from 3D models and how to use tools to configure the track to appear in the Main Menu and make it playable in the game. Leaderboards are supported in custom tracks as well, allowing everyone to compete on them just as with the official ones!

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

### Creating a New Track Directory
---------------

1. **Navigate to the Workshop Content Directory**: Access the Tracks section and locate the '__Ctrl+D - New Track' directory.
2. **Duplicate the Directory**: Select the directory and duplicate it by pressing Ctrl+D.
3. **Rename the Directory**: Rename the duplicated directory with your desired track's name.
4. **Change Scene Name**: Modify the track scene name.
5. **Open the Scene**.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/54908a6f-cce0-4d71-9bf2-c03ccaca4375)

### Mod Track Data Object
---------------
This is the core object for creating and configuring your track to be playable in The Karters 2! It contains all tools and configurations for each step required by the game.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/412506b0-db67-458e-b3d2-33aaa5fda447)

1. **PTK_ModTrackData Track Configuration (Parent)**: Contains the PTK_ModTrackData script with track configuration settings like Loop Mode, etc.
2. **Start Positions**: Used to place start positions for the players before the race.
3. **FinishLineBoundary**: This object is used to calculate if the player moved through the finish line.
4. **Boostpads**: Used to place boost pads on the track (you can have different boost pads for each lap).
5. **ItemBoxes**: Used to place item boxes on the track.
6. **Lap Road Blockers**: You can place road blockers on shortcut entries for during the 1st, 2nd, or 3rd lap so players can enter the shortcut only after, for example, the 2nd lap.
7. **AI Trick Jump Triggers**: Used to force AI players to jump on this spot to make a trick jump. Placed usually on ramps and big slopes.
8. **Ramp End BigFallDown Triggers**: These triggers are placed on really long jumps to inform the game that a character can perform a really long trick animation (2-3 seconds).
9. **Race Track Navigation Points**: Here you can configure AI race nav paths and points used for calculating race positions.
10. **Respawn Colliders**: Inside this object, you will place all colliders that will ensure that players stay within the boundaries of the track.
11. **Gameplay Colliders**: Colliders used for gameplay like road track colliders.
12. **Camera & PostProcessing**: Here you can configure camera post-process effects.
13. **Minimap**: Tools that allow you to generate a minimap image and minimap configuration for your track.

Extra Tool: **RoadPointsCreatorTool** - a tool used to easily create navigation points across the whole track.

### PTK_ModTrackData Track Configuration
---------------
Select the PTK_ModTrackData object in the scene and view the settings in the inspector on the right.
   * **Track Is Looped**: Does the track loop, or is it only a long track with the start at the beginning and finish at the end, like a great wall-like environment?
   * **Intro Cam Direction**: By default, the intro camera moves from right to center. This option allows you to flip the direction to Left to Center. Use it if the intro camera is going through borders. Usually, this can happen for the 4th and 8th player start positions (index 3 and 7).

### Finish Line
---------------
Move this object to your target position, orient it so it is facing forward (select the finish line, edit position, ensure you have local space selected, and see if the blue arrow is facing forward).

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/5013c807-7c07-4dd9-a100-9c40d54bd719)

# Race Track Editor & Environment Tools
Before the game release, we will also create a special Track Editing Tool that will allow shaping the race track without the requirement to use 3rd party software to build the track. Additionally, environment tools will allow automatically placing road elements like borders, props, and selecting road materials making environment creation very simple. Stay tuned for more news.
