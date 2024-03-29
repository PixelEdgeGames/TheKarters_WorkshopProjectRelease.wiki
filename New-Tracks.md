This page explains how to import or create a custom track from 3D models and how to use tools to configure the track to appear in the Main Menu and make it playable in the game. Leaderboards are supported in custom tracks as well, allowing everyone to compete on them just as with the official ones!

### Creating a New Track
---------------

1. **Navigate to the Workshop Content Directory**: Access the Tracks section and locate the '__Ctrl+D - New Track' directory.
2. **Duplicate the Directory**: Select the directory and duplicate it by pressing Ctrl+D.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/3de16679-b375-4dc7-82a0-a9b7a4e66a84)

3. **Rename the Directory**: Rename the duplicated directory with your desired track's name.
4. **Change Scene Name**: Modify the track scene name.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/fa883cc6-10e6-49b5-bca0-f2722c4def1f)

5. **Open the Scene**.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/8fa7936f-a589-49e4-b0c2-af00705dbd4e)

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

### Race Track Editor & Environment Tools
---------------
Before the game release, we will also create a special Track Editing Tool that will allow shaping the race track without the requirement to use 3rd party software to build the track. Additionally, environment tools will allow automatically placing road elements like borders, props, and selecting road materials making environment creation very simple. Stay tuned for more news.


### Setup your first track!
---------------
Go to the next page to see step by step process how to setup your first race track [Race Track - Setup](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/wiki/Track%E2%80%90Setup)