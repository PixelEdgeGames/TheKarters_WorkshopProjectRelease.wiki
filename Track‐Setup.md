Prev: [Track-Configuration](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/wiki/New-Tracks)
***

### Track Base Settings
---------------
Select the PTK_ModTrackData object in the scene and view the settings in the inspector on the right.
   * **Track Is Looped**: Does the track loop, or is it only a long track with the start at the beginning and finish at the end, like a great wall-like environment?
   * **Intro Cam Direction**: By default, the intro camera moves from right to center. This option allows you to flip the direction to Left to Center. Use it if the intro camera is going through borders. Usually, this can happen for the 4th and 8th player start positions (index 3 and 7).

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/ee611598-8557-4292-85b7-2b86ad38c957)

### Import or Create Track Environment
---------------
Special track editor tool is planned to be released before game launch, but until then you need to create the track and environment inside Unity Scene or import complete track directly into the scene if you created it in 3rd party tools like Blender.

1. Lets Start by creating directory where we will store all assets for our track. Import all your assets into this directory.
![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/2dbbf5be-fd30-44dc-bd33-1a0df89c3812)
2. We can also use all assets from original game. These assets are already integrated in the game so they are not included in Mod package making the custom track mod package waay smaller. If you would like to create custom version of the texture from original game or custom prefab - please first copy this asset into your directory so it will be included in Mod package (and others will be able to see it)
![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/fd558d74-938c-4400-b475-67031cf42c55)
3. Drag environment to scene view or create new one from scratch. You don't need to have race track mesh, you can race on simple boxes, terrain or anything you want - your imagination is the limit. In near future you will be also able to use custom track editor to shape any track you can think of.
![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/2865b25c-de24-4d66-b953-1d23dbfcb05c)

4. Setup all required logic for the race track. In the steps below you will learn how to configure everything to make this environment playable in the game

---------------
# Environment Setup for the game - Step by step
---------------


### Finish Line
---------------
* Position
  * Move this object to your target position
* Orientation
  * Orient it so it is facing forward (select the finish line, edit position, ensure you have local space selected, and see if the blue arrow is facing forward).
* Scale
  * Set the size of the finish line by chaning its scale. Lap will be counted only if player pass through visible box so ensure the finish line is a little below the race track and sides of finish line are wide enough to cover track width.


![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/5013c807-7c07-4dd9-a100-9c40d54bd719)