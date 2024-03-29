Prev: [Track-Configuration](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/wiki/New-Tracks)
***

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

4. Add MeshCollider component to each element that player can drive on (road and other elements placed on road). Terrains contains colliders by default.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/63206932-5610-4b15-b8e2-36b3bd2821c3)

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

### Colliders Types
---------------

There are 4 types of behaviours when player is touching or driving on Colliders. 
* Ground Collider - Player can drive and jump on this type of collider.
* Wall Collider - Player can't drive on this type of collider. He will slide down if he is driving on wall-collider & player can't jump on wall colliders.
* Flat Respawn Collider - Used on environment elements outside race track. We don't want to respawn player when player touches the environment element in air, we only want to respawn player when he land outside of the race track. Thats why we are using this type of colliders on big rocks or trees outside race track, so player can still touch them during shortcuts, but can't land on them.
* Always Respawn Collider - player will be respawned instantly, always just after touching. These types of colliders are usually invisible, placed far outside race track - enabling players to make shortcuts close behind borders but not allowing players to cross to other half of the track. This type of collider is also used on small elements behind borders so player will be respawned upon landing outside the borders.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/0b881c90-bed2-4e54-8cae-2fa04ca1e626)

To add collider, please select target object (ensure it has MeshRenderer component) and add Mesh Collider by clicking button 'Add Component' and searching for 'Mesh Collider'

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/07ba6248-1700-4fee-8c3c-a0d8037604b4)

Next, select collider type by choosing Layer:

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/b4a4d779-aa17-42f1-bd4b-c253536649d9)

Repeat this process for each environment object that player can touch.

### Extra Colliders
---------------

You can also create simple shapes that will be used for respawning players if player go too far from track or to fill the spots in the environment to ensure there are no holes in environemnt colliders that player can use to cheat. It is best to create these colliders in correct parents in hierarchy to easily find them in the future. You can right mouse click on the object and create 3D -> Cube

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/1f92cec6-781d-4c82-b94d-b05a5ab399bf)

After creation, select this model, assign correct material by drag and dropping onto object or assigining it in inspector, choose correct layer and at the end you can disable MeshRenderer so it won't be visible during gameplay. (Using tool in next part, you can easily Show/Hide mesh renderers with collider material assigned)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/327810e8-ac38-4474-b54c-b98fece65872)

### Wall/Respawn Mesh Collider Spline Tool
---------------

The Karters 2 Modding Project will have advanced track creation tool, that will contain all required tools to create epic race track.
Sometimes you may want to just import and configure custom race track created in external 3D software. 

Ground:

In this case you will need to add Mesh Colliders to environement and set Ground Collider on ground/race track. If your original mesh will have unreagular shapes or other elements on ground that you want to make more smooth, then we suggest to smooth/edit ground mesh in external software like Blender.

Walls & Respawn Colliders

Custom environemnts usually have good layout to drive, but may be lacking smooth walls that will make racing and colliding with side of the track smooth. To make it easier to create border colliders and respawn walls, you can use our simple mesh spline tool to quickly create and edit walls.

This tool main purpose is to create race points across the race track for AI navigation points, but we can also use this tool to create wall meshes and edit them.

Drag & Drop Road Points Creator tool on scene

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/07c76162-deae-4285-86c6-db9232d0a3ad)

Select this object on scene and Enable mesh generation

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/a543b39c-0ce7-4e6e-80af-4c8d4bc54da3)

To create spline points - click on 'Create/Edit source points'

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/1f0d4f5d-5202-4314-8270-055e72ff0f4a)

Use Right Mouse button down to navigate camera in scene view
Use Left Mouse Click on scene to create point on raycasted collider. This tool raycast scene to search for collision, so ensure your ground model have MeshCollider assigned.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/2d519fa2-1088-430c-a89b-c0ab14e4da28)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/47e7cbf0-4bd9-4296-8aa6-a3c4490bb70d)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/b84449ba-bfbf-4047-9e25-0216f6e5badd)

Press Stop Creating Points to finish creating points

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/4599b397-bba9-4de6-9b8c-6eb317e28ce1)

Creating Points in Hierarchy

Placing points using 'Create/Edit source points' is suggested mode for placing new points but you may want to create points without raycasting help.
When Click-Point-Creation is disabled, you can select last point in Hierarchy and press CTRL+D to duplicate it and move it on the scene. 
(Points order in Hierarchy determines spline creation order)

After duplicating sphere point, move it to target position. 

Placing points this way you need to ensure the point is placed in correct height because raycasted is disabled during placement by hand. 

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/7396ec67-86fe-44c3-be7e-312b4e29e329)
![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/01e69099-2978-415e-b86c-fd2c9f1c86ea)
![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/ec36f8e9-da6d-4272-a5d7-a259b93eb093)


Editing Points
After points placement you can move points to edit their position to match visual environemnt borders. You can also change wall height at currently selected point
![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/9f3e9188-5736-4044-959f-3fce7705a313)
![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/b081099a-7947-4436-a756-f356cb59d123)

Wall Properties 

You can edit each created point height by clicking it and changing their property or you can set default height for newly created point directly in Main Tool.

Additionaly you need to select if you are creating wall for left side of the track or right side. Player can collider only with one (visible) side of the wall, so creating left wall side we need to set WALL_LEFT to ensure wall mesh will be visible from the road center

Collider Layer : select if mesh collider should be treated as wall/always respawn colliders.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/a8ee4a75-b14c-440e-8341-f8da8090c16f)

# Debugging Colliders
---------------

Colliders are crucial elements for the game and can greatly affect player experience but also possibility for exploting the track.
It is very important to ensure that there are no places without colliders. Environemnt racetrack should be fully covered by colliders to ensure player won't fall into empty space which will result in falling without respawn.

By going to PixelTools->EnviroTools->Enviro Colliders Preview , you can open special tool that will allow you to verify and see colliders in scene:
* Hide all environment and display only colliders that have Collider Layers set ( you will see empty gaps in environment in places where collider with layer is missing)
* Toggle extra colliders visibility (meshes that have assigned collider materials) - it will allow you to hide or show meshes used only for colliding purposes
* Fix meshes that have assigned collider BUT layer is not set to one of the supported Collider layers.
* Fix meshes that have assigned Layer BUT are missing colliders

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/f8dda1b1-be0f-4c82-b4d8-88742e66d9c2)


# Debugging Colliders - Display Colliders Only ( hide everything elese)
---------------

Activating the tool by pressing 'View Enviro Colliders' will hide all environment models that have not assigned one of the collider layers (ground collider/ wall collider/ flat respawn/ always respawn). This will allow to detect empty spots in environement that have no colliders or layers are not yet assigned.

For example below, road has collider but we forget to set the layer to 'Ground Collider'
After activiating debug view we can see that the road dissapeared because Layer on road is set to 'Default'and not any of supported Collider Layers:

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/82e6274d-d73a-4da6-abc7-160ff9329cfd)

After setting road Layer to Ground Collider, we can see it in debug view now. This way we are sure that player vehicle will be able to drive on road as well.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/4966ef32-b778-440d-b931-1a5f14639e6d)

# Debugging Colliders - Extra Colliders Visibility Toggle
---------------

If you assigned Colliding Material to the mesh, then you can easily toggle their visibility in the game using the tool as well. 

It is helpfull because these meshes are not visible to the players - they are used only for colliding purposes. 
This button will allow you to easily toogle their visibiliy on and off so you can be sure that you see all colliding meshes on scene

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/c798ad75-c9c7-4e0e-93de-135c508fc53f)

# Debugging Colliders - Missing Colliders /  Missing Layers
---------------

Additionally in the tool you can see the list of objects that has missing colliders or missing correct layers. 
You can easily click on problematic object to find it on hierarchy and fix the one of 2 possible issues:

1. Object that have correct LAYER but are MISSING COLLIDER. You propably forgot to add MeshCollider to this mesh. 

2. Objects that have Collider but are MISSING LAYER. You propably forgot to set correct layer

You can click on displayed element in Window to find the object in the Hierarchy 

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/05e386f4-9217-4618-9199-2bcd9f204f2d)

After adding MeshCollider to (1) and setting Layer in (2) both error messages dissapeared

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/86a5fe15-2e75-42d6-9478-5d435b4ae56e)


### Core Gameplay Testing
---------------

Setting Start position, Finish Line and proper colliders will allow you to make proper tests and balance gameplay in terms of shortcuts, roads, alternatives and other racing-gameplay related design specifics. When you are happy with the track design you can move to the final step : setting gameplay elements like Item Boxes, AI Road Paths & Alternatives, Road Blockers, Ramps and Boostpads. You can do this anytime, but it is best to have base track shape before putting much time into configuring race track with these elements.
