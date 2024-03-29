# Colliders
---------------
To allow player to drive on our environment or to respawn player if he fall outside the race track - we need to add and setup colliders for meshes and set correct Layers (collider types).

We don't need to add collider to every mesh.
For example we are not adding colliders to borders 3D models. we will just place smooth wall-mesh and this mesh will have collider that will ensure the player-collisions are smooth. Another example is that we don't add collider to every small object that is placed on the ground outside of the race track for player to be respawned. Instead we will create single 3D Cube with Collider that will cover this place.

What is important is that there won't be any wholes and spots without collider covering environment that player can use for cheat or fall under the track - more about that you can read below.

### Colliders Types
---------------

There are 4 types of behaviours when player is touching or driving on Colliders. 
* Ground Collider - Player can drive and jump on this type of collider.
* Wall Collider - Player can't drive on this type of collider. He will slide down if he is driving on wall-collider & player can't jump on wall colliders.
* Flat Respawn Collider - Used on environment elements outside race track. We don't want to respawn player when player touches the environment element in air, we only want to respawn player when he land outside of the race track. Thats why we are using this type of colliders on big rocks or trees outside race track, so player can still touch them during shortcuts, but can't land on them.
* Always Respawn Collider - player will be respawned instantly, always just after touching. These types of colliders are usually invisible, placed far outside race track - enabling players to make shortcuts close behind borders but not allowing players to cross to other half of the track. This type of collider is also used on small elements behind borders so player will be respawned upon landing outside the borders.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/0b881c90-bed2-4e54-8cae-2fa04ca1e626)

### Adding Colliders to MeshRenderers
---------------

To add collider, please select target object (ensure it has MeshRenderer component) and add Mesh Collider by clicking button 'Add Component' and searching for 'Mesh Collider'. In the example below we will add MeshCollider and set its type for our racetrack road.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/07ba6248-1700-4fee-8c3c-a0d8037604b4)

Next, select collider type by choosing Layer:

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/b4a4d779-aa17-42f1-bd4b-c253536649d9)

Repeat this process for each environment object that player can touch.


# Core - Track Colliders
---------------

If you want just to create and test your race track you will need to at least add MeshColliders to your race track mesh and set its type to Ground Collider. This will allow you to drive on race track it and test gameplay, alternatives, shortcuts, start positions and boostpads.

# Finalize - Wall & Respawn Colliders + Debugging
---------------

If you are happy with your track shape and design, you can finalize Colliders configuration for your track by adding walls and respawn colliders, so the whole racing and gameplay experience will be perfect.

Also in the section at the end you can find documentation about Debugging colliders. This is very important to ensure there won't be any holes in environments or any missing colliders that player can use to cheat/skip part of the track.

This process may take some time so it is best to do it after you are happy with the track design, gameplay and ideas :)

### Extra Colliders
---------------

You can also create simple shapes that will be used for respawning players if player go too far from track or to fill the spots in the environment to ensure there are no holes in environemnt colliders that player can use to cheat. It is best to create these colliders in correct parents in hierarchy to easily find them in the future. You can right mouse click on the object and create 3D -> Cube

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/1f92cec6-781d-4c82-b94d-b05a5ab399bf)

After creation, select this model, assign correct material by drag and dropping onto object or assigining it in inspector, choose correct layer and at the end you can disable MeshRenderer so it won't be visible during gameplay. (Using tool in next part, you can easily Show/Hide mesh renderers with collider material assigned)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/327810e8-ac38-4474-b54c-b98fece65872)

# Wall Mesh Collider Spline Tool
---------------

The Karters 2 Modding Project will have advanced track creation tool, that will contain all required tools to create epic race track.
Sometimes you may want to just import and configure custom race track created in external 3D software. 

Custom environemnts usually have good layout to drive, but may be lacking of smooth walls that will make racing and colliding with side of the track smooth. To make it easier to create border colliders and respawn walls, you can use our simple mesh spline tool to quickly create and edit walls.

This tool main purpose is to create race points across the race track for AI navigation points, but we can also use this tool to create wall meshes and edit them.

### Drag & Drop Road Points Creator tool on scene

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/07c76162-deae-4285-86c6-db9232d0a3ad)

Select this object on scene and Enable mesh generation

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/a543b39c-0ce7-4e6e-80af-4c8d4bc54da3)

### Wall Properties 

* Wall Height: You can edit each created point height by clicking it and changing their property or you can set default height for newly created point directly in Main Tool.

* Wall Type (LEFT/RIGHT): you need to select if you are creating wall for left side of the track or right side. Player can collider only with one (visible) side of the wall, so creating left wall side we need to set WALL_LEFT to ensure wall mesh will be visible from the road center

* Collider Type (Layer): select if mesh collider should be treated as wall/always respawn colliders.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/a8ee4a75-b14c-440e-8341-f8da8090c16f)

### Start Creating Mesh

To create spline points - click on 'Create/Edit source points'

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/1f0d4f5d-5202-4314-8270-055e72ff0f4a)

Use Right Mouse button down to navigate camera in scene view

**Use Left Mouse Click on scene to create point** on raycasted collider. This tool raycast scene to search for collision, so ensure your ground model have MeshCollider assigned.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/2d519fa2-1088-430c-a89b-c0ab14e4da28)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/47e7cbf0-4bd9-4296-8aa6-a3c4490bb70d)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/b84449ba-bfbf-4047-9e25-0216f6e5badd)

Press Stop Creating Points to finish creating points

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/4599b397-bba9-4de6-9b8c-6eb317e28ce1)

### Creating Points in Hierarchy (optional)

Placing points using 'Create/Edit source points' is suggested mode for placing new points but you may want to create points without raycasting help.
When Click-Point-Creation is disabled, you can select last point in Hierarchy and press CTRL+D to duplicate it and move it on the scene. 
(Points order in Hierarchy determines spline creation order)

After duplicating sphere point, move it to target position. 

Placing points this way you need to ensure the point is placed in correct height because raycasted is disabled during placement by hand. 

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/7396ec67-86fe-44c3-be7e-312b4e29e329)
![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/01e69099-2978-415e-b86c-fd2c9f1c86ea)
![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/ec36f8e9-da6d-4272-a5d7-a259b93eb093)


### Editing Points
After points placement you can move points to edit their position to match visual environemnt borders. You can also change wall height at currently selected point
![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/9f3e9188-5736-4044-959f-3fce7705a313)
![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/b081099a-7947-4436-a756-f356cb59d123)

# Custom Environment - Ground Colliders
---------------

You will need to add Mesh Colliders to environement and set Ground Collider on ground/race track so player can drive on it. Unfortunately ground may not be always smooth and have elements that will make driving on it unpredioctable, or player will jump on non-intended bumpers that the road has.
 If your original mesh will have unreagular shapes or other elements on ground that you want to make more smooth, we suggest to smooth/edit ground mesh in external software like Blender. We will show how you can do that soon.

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


### Display Colliders Only ( hide everything elese)
---------------

Activating the tool by pressing 'View Enviro Colliders' will hide all environment models that have not assigned one of the collider layers (ground collider/ wall collider/ flat respawn/ always respawn). This will allow to detect empty spots in environement that have no colliders or layers are not yet assigned.

For example below, road has collider but we forget to set the layer to 'Ground Collider'
After activiating debug view we can see that the road dissapeared because Layer on road is set to 'Default'and not any of supported Collider Layers:

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/82e6274d-d73a-4da6-abc7-160ff9329cfd)

After setting road Layer to Ground Collider, we can see it in debug view now. This way we are sure that player vehicle will be able to drive on road as well.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/4966ef32-b778-440d-b931-1a5f14639e6d)

### Extra Colliders Visibility Toggle
---------------

If you assigned Colliding Material to the mesh, then you can easily toggle their visibility in the game using the tool as well. 

It is helpfull because these meshes are not visible to the players - they are used only for colliding purposes. 
This button will allow you to easily toogle their visibiliy on and off so you can be sure that you see all colliding meshes on scene

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/c798ad75-c9c7-4e0e-93de-135c508fc53f)

### Missing Colliders /  Missing Layers Info
---------------

Additionally in the tool you can see the list of objects that has missing colliders or missing correct layers. 
You can easily click on problematic object to find it on hierarchy and fix the one of 2 possible issues:

1. Object that have correct LAYER but are MISSING COLLIDER. You propably forgot to add MeshCollider to this mesh. 

2. Objects that have Collider but are MISSING LAYER. You propably forgot to set correct layer

You can click on displayed element in Window to find the object in the Hierarchy 

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/05e386f4-9217-4618-9199-2bcd9f204f2d)

After adding MeshCollider to (1) and setting Layer in (2) both error messages dissapeared

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/86a5fe15-2e75-42d6-9478-5d435b4ae56e)