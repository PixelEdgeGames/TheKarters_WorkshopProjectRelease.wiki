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

# Navigation Points - Main Road
------------------

This is important part before setting AI paths, ItemBoxes and other gameplay related elements. In this step we will place navigation points across whole track, so ensure your track won't change much because you will need to modify these points so they will be up-to-date with the track. 

These navigation points are used by AI paths and Race Position calculation algorithm. They will also help us to place item-boxes on race track in correct distances from finish line.

Select or create new Road Point Tool

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/3c043c7a-3c77-4f05-b564-dd10e73f041a)

Change Scene rendering type to 'Shaded Wireframe' this will help us to place points in best spots. You can switch it back to Shaded after points setup. This view will display your mesh triangles on top of the models.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/41fa21c8-5302-4ddf-84b8-37c8c793a2fb)

Press Create/Edit Source Points to start Creating Points (you won't be able to select other objects druing points creation)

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

In the example below we placed the points in the middle of road but closer to the ramp we choosed to place the points on the middle part of the road next to the ramp on the ramp. This way AI will avoid ramp ( or obstacle)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/f7cd7f73-455f-425c-854c-a94948f7caca)

Place points only on Main Road we will work on alternatives later

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/98f2f76a-bcd7-4d6a-8879-544ebeed88f3)
![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/7fc12a27-0cbf-43ae-ac10-b14fff2b5539)

For Main Road (looped track) we started just after finish line and we make points up to before finish line:

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/58ca4be9-495e-41a7-bfee-8e1ec6b6423a)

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

You can disable Shaded Wireframe now, we won't need it anymore - switch back to Shaded

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/f09e8f46-1895-48b3-89ed-f57ffe3b8f38)

# Navigation Tracks - Generating Road Points
------------------

Now we will construct AI navigation paths using generated road points.

Select Road Points for Main Road (1) and press Generate Road Path (2) - this will generate road path object inside. Please move this object to Road Track NavPoints Generator - MainRoad parent

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/20899b79-6681-4c46-afb8-77b82ca31ec4)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/697d01de-b717-4493-8fbf-2099cc6096d5)

Do the same for other segments

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/a80bd441-7ade-400d-9f14-2759ba07caf9)

# Navigation Tracks - Main Road: Before & After Finish Line Configuration
------------------

Select Nav Points Generator and assign Before Finish Line point and After Finish Line point from Main Road in hierarchy. Ensure you selected and dragged correct points (1st before finish line to before finish line, and 1st after finish line to after finish line)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/285ee8bc-cd79-47c8-b1c2-f09455428589)

In our case before finish line point was number 280 and after finish line was 0. After succesfully assigned points you should see AI road path along with road witdth indicators like in the screen below

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/34fb532f-a938-423d-90ac-16b8d511b717)

# Navigation Tracks - Alternative Roads
------------------

You can create multiple alternative roads for AI. Alternative road will include choosed segments so you can create different routes with different segments. This way AI will be able to drive in other alternative roads as well. You can also specify which road AI should use in which lap in case that any shortcut is unlocked in for example 3rd lap - more on that later.

Select NavPoints Generator and add new Alternative Road by pressing +

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/40ccd535-ecf2-4e2d-ab37-a70b7e1a03ab)

You created the new alternative path. In the screen below you can see that the main road is indicated by white line. Check 'Display Path Preview' to show this alternative path bezier

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/7d83f9fa-e334-4009-a953-717a8dbb46e1)

Color will change to Blue and will cover main road because we didn't use any segments yet (so it is the same as our current main road)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/36c4576b-bf83-4fd4-baea-353b8a0ccf64)

Select 'Use Breach' for path to use Segment no1

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/94630ab1-0cb7-45e8-9b18-29883d02463e)

Segment are connected with Main Road. Sometimes the connection is not smooth and will result in bad AI behaviour during Segment Entry or Exit.
Entry and Exit property values will allow us to fix it. They will tell the path to connect to main road with an offset. In the screen below you can see that the exit of the segment is connected to the point in square - we will tell the path to use further point on segment exit.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/c59e0955-60f7-4351-88ca-131b27cfb81e)

In the screen below we configured path exit to use 3 points further along the path (we have an option to use eariel points but in this case we want to connect a little further on main road to fix the connection). This will make the road smooth and possible to drive for AI

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/c9b19d27-4043-4abf-b3d2-9759a7882b37)

Disable Alternative Path preview if you dont longer need it (so we can see Main Road / other alternative paths)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/3df56a58-b686-4760-9eb3-e20316fc0d4e)

You can create new Alternative path by pressing + icon again and selecting segments (you can use one or multiple segments)
In the case below we created 2nd alternative road and we decided to de-select 1st segment so our new path will use only 2nd segment

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/8f684d11-9b53-402d-88a0-93bfa8c9bda6)

Disable Alternative Path preview if you dont longer need it (so we can see Main Road / other alternative paths)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/3df56a58-b686-4760-9eb3-e20316fc0d4e)

And that is all - our AIs will be able to drive with you. You will need to test how AI behave and tweak the Path Points in problematic areas like where theere are obstacles on road, but AI should drive really well without any tweaks required :)

# Navigation Tracks - Road Width
------------------

For each of the created road we need to ensure that the points are positioned correctly for AI to drive without issues but also that the Road Width is configured correctly as well. AI races are trying to avoid each other and to drive in most optimal or worse path. They are using road width to determine where they can drive and we need to make sure the width of the road is not higher then the road itself.

Validate Main Road but also Display Bezier for Road Alternatives to see if everything is as it should. In the example below we can see that alternative road 1 has the road points that are too wide - wider then the track.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/2f60d6b3-44e9-45be-8dad-1a92336d8d95)

When you select road point then you will see multiple tools to help you edit the track.

You can move the single point by hand but also move multiple points at once by pressing 'Move Points to Left' or Right button. This button will move the point to left or right, but also smoothly move the previous and next buttons as well, ensuring the track shape will remain smooth.
It is used when you need to tweak the path for AI or edit path so they will avoid obstacles better

Another buttons are used for changing track width - press them to decrease or increase track width. Width of the track point will also affect other points as well.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/ce57b1ca-399c-4728-a242-fa2f9c23525b)
![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/8ac773af-f3d4-47f8-ba48-64723fe2e784)

You can see the track width changed smoothly, before segment entrance. Ensure other paths and other part of the tracks have correct width as well.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/ac8c2164-39c1-4822-826c-30fe01fbda26)

It is good idea to make track width really small on parts where AI need to be very precise or avoid obstacles. This will help AI to drive without issues on selected path. The track width and how the AI will enter the segment or how it will drive before obstacle are important for AI to drive smoothly and not bump into obstacles :)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/bc650511-1613-400a-b938-e3f1114e973e)

If AI should avoid obstacle - ensure that the road width is small as well so AI won't go through obstacle

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/b3447eec-01ba-442b-b610-8785a9c5bf7d)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/bb78ac1f-27b8-45db-bd39-917a36598748)

# No Respawn Points
------------------

The game uses road points to determine where player should be respawned if he fall outside the track. To avoid respawning player in air where we don't have race track, we need to set the points where we don't want the player to be respawned on as marked for No Respawn

Select points where player should not be respawned and click on checkbox selected on screen

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/05a5888f-b38d-4af3-a764-a6a8e2266617)

After pressing on single point again - the spheres should turn red, indicating the respawn won't be possible on these points

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/c0a9d402-ad93-463d-884e-52d014e20e29)


# Navigation Tracks - Generate Paths
------------------

Final step is to generate paths - press the generate paths button (you can also press other buttons to ensure everything is initialized)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/99d1b1a0-4096-4ca9-a258-7cee03490d5f)

And that is all - AI should be able to drive on road without any isses. We can move to the final step of configuring gameplay on your race track!


# Item Boxes
------------------

For best gameplay experience Item Boxes should be placed in a specific way to avoid giving the players items too often or too rare.
You should place the item boxes with this suggestions:
* First Item Boxes should be placed around 500m AFTER the finish line (400-600m are good as well)
* Next ItmeBoxes should be placed EVERY 1000m from the previous one
* Last Item Boxes should be placed 1500m BEFORE finish line 

Placing item boxes 1500m before finish line will ensure player will still have a chance to use item, but items won't affect the race result as much as getting and using item just before finish line. So last item boxes should not be placed 1000m after previous one, but 1500m before finish line.

So if the Track length is 5 500, item boxes should be placed:
1st - 500m, 2nd - 1 500 (+1000), 3rd - 2 500 (+1000), 4th - 4 000 (Finish Line -1500)

To get an idea about distances on track, we can use Road Nav Points generated in previous step. After generation they contain information about distance from finish line:

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/9cc1d7ad-b415-4694-b0b8-1517bce390b4)

Lets find the position where 500m of track is. It is good rule of thumb that players will be able to see item boxes from far away, so if the 500m~ distance is just after the corner, please consider placing it a little eariel or further away than 500m so players will be able to see them for some time.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/99d1cdb9-ba6c-400c-8562-b316b6c75283)

Drag & Drop Item Boxes seperator on scene or duplicate existing one using CTRL+D

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/2a0c653f-6f50-4084-bf0e-9884f3d33135)

Move the Item Box & Seperator object to target position and align the quad on track and set this parent orientation so it will be perpendicular to race track. 

If there are move item boxes in the seperator line than needed, disable not used item boxes in hierarchy. Disable/Enable starting from the last itemboxes in Hierarchy. Item Boxes will be automatically seperated and aligned in next steps.

In the example below you can see that 2 item boxes are outside of the track (there are too many in the seperator) - select them and disable them

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/86284075-9eb8-4799-a465-2e317b0fb617)

Final Step is to align their height to the race track. Please click on button 'Refresh Item Boxes' Positions to refresh their seperation and raycast ground below them to set their height as well

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/227eee66-08e0-4408-a6d3-29331566f731)

After clicking the button you can see they are not aligned correctly on the ground. It is important to align them on ground after moving them to ensure players will be able to drive through them (and they wont be above or below the track)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/19709177-8f5a-4e87-b5b1-cc6dacd71dc3)

And that is all, Move the next Item Boxes Seperator pack on scene or CTRL+D current one and move them to next position. 
Of course you can place multiple item box lines in the part of the track (for example on alternative road you will need to place item boxes for players that are driving on my road and another ones for players on alternative road)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/f07d1b55-5134-4db3-9128-3ae34c165df4)


# Jump Triggers - AI
------------------

Jump Triggers are used for AI to tell the AI players to perform trick in this very spot. AI alogorithm doesn't try to determine where to perform jump-trick and a lot of times it will succesfully perform trick because of the way they drive, but to make the AI a little better on the track we can ensure they will always perform trick-jump in some track areas to ensure they will gain extra speed from boost landing - just as players.

You can force AI Player to make jump-trick but sometimes you may want to stop AI players from jumping, you can place the trigger for this reason as well.

If you want to force AI jump-trick in specific place, please enable the trigger and move it to target position, orient and scale so when the AI drive through it, he will know to jump-trick. You can place it a little before target jump.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/08e33cae-b071-48dc-97c9-81732153c7ef)

To place more jummp-triggers, duplicate it using CTRL+D

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/17d29a05-a9de-4ef6-9c5f-91b8bd136bfa)


# BigFall Down - Very long animation trick triggers
------------------

Characters have very long animations during performing trick-jump that will last for 2 or even 3 seconds. Character can perform these trick only on spots where he will be in air for really long time to have enough time in air to finish the trick. To make the game know that character can perform this really cool and long trick, we need to let it know by placing special trigger on race track.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/90544cda-ceba-4b47-8ec3-93d7f6b2b771)

# Road Blockers
------------------

### Introduction & Examples

The game is supporting really cool feature to place environment meshes like Gate to block alternative road and remove this obstacle making the alternative possible to drive only after 1st lap. 

This feature adds a lot to the gameplay because player will need to drive using main road only during 1st lap and on 2nd lap he will be able to use alternative road because this road entrance won't be blockedd anymore.

You can design this blocker to be impossible to jump over, or leave a very-very small possibility that players with enough skill will be able to jump over the obstacle in 1st lap even tho it is unlocked in 2nd/3rd lap.

Players can use Teleport Dash to jump through the barrier during teleportation, but no additionall setup is required to support that.

For example in Molten Mile track we are blocking this shortcut during 1st and 2nd lap (it is unlocked during 3rd lap). In this case it is possible to jump over the blockers with enough speed and skill

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/abe44a06-94ec-4cc2-96ba-87c197358d67)

Another examples

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/d4febc6b-20db-4135-8448-dd30040f666a)

In this case the time gain that player will get after jumping obstacle over would be too big, that's why we ensured it won't be possible to jump over this obstacle

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/89cd5be6-a539-439a-9eb8-0d4f69bc45be)

### Setting Up Road Blockers

Setting road blockers is very easy - we just need to place colliders and visual environment in target parent and these object will be disabled in 2nd/3rd/4th+ lap

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/ddd53d0e-dc6f-4487-9242-26c85361e972)

If we want to block the road in a way that this blocker will be removed in 2nd lap - we need to create blocker inside 'RoadBlockers Hidden from hud lap nr 2/3' object like in screen below. 

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/14a883be-e7eb-4b72-bd33-f03b197dee63)

Lets Create main colliders that will block the players to go through it. Ensure these colliders don't have any gaps that player can use to go through it.
In the example below I created 2 big 3D Cubes and stretched them in alternative entrance. When your Gate will have enviro meshes like columns or other elements - add to each of MeshRenderer collider as well (MeshCollider)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/5718fba2-95a7-422a-865e-436e0d3ce1fb)

We can disable MeshRenderers on our Colliders so they won't block our view

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/db1db96d-c2bd-44a8-9f59-2f6652e8a9c1)

Now lets create our blocker visuals so player will know that he can't drive there right now. Add 'Mesh Collider' component to each visual meshes as well 

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/4b6ce5dd-ea73-42d1-8a80-e51f7733c067)

Our road blockers contains now 2 solid Cubes to make sure that player won't be able to find small hole inside blocker environemnt + we have created environemnt to present our blocker (with MeshColliders added as well)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/045f2eb8-85bc-4302-b48a-85908947cc85)


### Road Blockers - AI Path Navigation

If the road is blocked by road blocker we need to inform AI that they can't use the segment path if it is blocked.

In the example below 'Segment 2' of road Path is blocked by the road blocker. Select the blocker parent where this blocker is created and in the inspector check that 'Segment 2' is affected and AI won't be able to drive throgh it until this blocker dissapear in 2nd lap

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/eeeef38e-1ede-4ab4-bcfe-d4aed620733a)


# Minimap
------------------

This is the final step of the track creation - we need to generate minimap for our race track!

The process is really simple - in hierarchy you will find MinimapRoadRender object and inside that object you will find '__Put 3D Models HERE' : as name suggest we will drag and drop our road models inside that object so minimap will have them

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/7ff9cad7-7313-4255-9ea6-a5fd036f538e)

Duplicate your road model and drag and drop your model inside '__PUT 3D Models HERE' parent . 
It is important that you don't change the road position from the original that is currently in environment, so our minimap will render the road excatly where the road in environment is currently.

Notice that the scene view will change and only this road from minimap will be rendered. 
When you select any other object other than minimap or its child, then scene view will return to normal

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/f6463d68-4ab6-4f09-a7ca-004afc13cadc)

Drag and drop minimap road material on the track to assign default color for our road on minimap. If your minimap have alternative roads and meshes are seperated, then you can drag and drop 'Shortcut Color' material on alternative road to improve clarity on minimap. You can also use any other color or texture on roaad if you want.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/8e71d17d-2822-4fba-83b5-8e9d97751d0e)

### Changing Position and Size of Minimap

We need to align our camera so it will cover the whole race track - Minimap Road Render Base and use tools selected in inspector to change minimap size and move its position so it will cover the whole race track. (you can press and hold on X/Y position and drag the mouse to move it smoothly)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/b8423ed9-220b-489d-84f8-0ea4a058f5af)

As you can see in the example below, the road is inside minimap square after changing parameters in inspector

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/bf28cb7f-3284-4e40-a30f-d9bbe9b770af)


### Generating Minimap

Press 'Render Minimap' button in the inspector to generate minimap. Open Directory dialog will appear - by default your scene directory will be selected and it is suggested to save it there - choose that directory.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/4e8f4013-c351-4c7a-a0f2-d8f071669d66)

After a few seconds you should see dialog information that minimap generation was sucessfull and you should see rendered minimap in Game View as well (small box)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/0ab6ba04-3ce9-4265-b089-8d8b6ebaf1ca)

Press Ctrl + S or File->Save to save scene. Minimap is ready!

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/e236387b-a51a-4ab2-9d77-1a4be28d8f24)

You can find your minimap PNG file by Clicking on MinimapInfo object or by navigating to scene folder directly. Minimap image has rendered finish line inside & it is taking into account layered road meshes with correct borders rendereing. You can edit minimap further in 2D software if you want to, but do not change minimap position or aligenement inside.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/db44b03f-fdc0-4817-b15a-47c472e60ee8)


