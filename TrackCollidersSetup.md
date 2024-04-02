# Colliders
---------------
To enable player interaction with the environment, driving on race track or to respawn the player if they fall off the race track, we need to add and set up colliders for meshes and assign the correct Layers (collider types).

It's not necessary to add a collider to every mesh.
For instance, we don't add colliders to border 3D models; instead, we place a smooth wall-mesh with a collider to ensure player collisions are smooth. Similarly, we don't add a collider to every small object placed on the ground outside the race track for player respawning. We create a single 3D Cube with a Collider that covers this area.

The key is ensuring there are no holes or spots without collider coverage in the environment that players could exploit for cheating or falling under the track - more on this below.

### Collider Types
---------------

Players interact with four types of collider behaviors:
* **Ground Collider** - Players can drive and jump on this type of collider.
* **Wall Collider** - Players cannot drive on this type of collider; they will slide down if driving on a wall collider and cannot jump on it.
* **Flat Respawn Collider** - Used for environmental elements outside the race track. Players are respawned only on the flat part of the mesh. We only want to respawn the player when they **LAND ** outside of the race track, not when they touch the environmental element in the air. This type of collider is used on large rocks or trees outside the race track, **allowing players to touch them during shortcuts but not land on them**.
* **Always Respawn Collider** - Players are respawned instantly upon touching. These colliders are usually invisible, placed far outside the race track to allow shortcuts close behind borders but not permit crossing to the other half of the track. This type is also used on small elements behind borders to respawn players who land outside the borders.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/0b881c90-bed2-4e54-8cae-2fa04ca1e626)

### Adding Colliders to MeshRenderers
---------------

To add a collider, select the target object (ensure it has a MeshRenderer component) and add a Mesh Collider by clicking the 'Add Component' button and searching for 'Mesh Collider'. In the example below, we will add a MeshCollider and set its type for our racetrack road.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/07ba6248-1700-4fee-8c3c-a0d8037604b4)

Next, select the collider type by choosing the Layer:

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/b4a4d779-aa17-42f1-bd4b-c253536649d9)

Repeat this process for each environment object that players can interact with.


# Core - Track Colliders
---------------

To test your race track, at a minimum, you must add MeshColliders to your race track mesh and set its type to Ground Collider. This enables driving on the track and testing gameplay elements such as alternatives, shortcuts, start positions, and boost pads.

# Finalize - Wall & Respawn Colliders + Debugging
---------------

Once satisfied with your track's shape and design, you can finalize the Collider configuration by adding walls and respawn colliders to enhance the racing and gameplay experience.

Additionally, at the end of this section, you'll find documentation on debugging colliders. This step is crucial to ensure no holes in the environment or missing colliders that players could exploit to cheat/skip parts of the track.

This process can be time-consuming, so it's best to undertake it once you are content with the track design, gameplay, and concepts :)

### Extra Colliders
---------------

You can also create simple shapes used for respawning players if they stray too far from the track or to fill spots in the environment, ensuring no holes in environment colliders that players could exploit. It's best to create these colliders under the correct parents in the hierarchy for easy future reference. You can right-click on the object and create 3D -> Cube.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/1f92cec6-781d-4c82-b94d-b05a5ab399bf)

After creation, select this model, assign the correct material by dragging and dropping onto the object or assigning it in the inspector, choose the correct layer, and finally, you can disable the MeshRenderer so it won't be visible during gameplay. (Using the tool in the next part, you can easily Show/Hide mesh renderers with collider material assigned.)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/327810e8-ac38-4474-b54c-b98fece65872)

# Wall Mesh Collider Spline Tool
---------------

The Karters 2 Modding Project includes an advanced track creation tool, equipped with all the necessary tools to create an epic race track. However, sometimes you might want to import and configure a custom race track created in external 3D software.

Custom environments typically have a good layout for driving but may lack smooth walls that facilitate smooth racing and collisions with the track's sides. Our simple mesh spline tool makes it easier to create border colliders and respawn walls.

This tool's main purpose is to create race points across the race track for AI navigation points, but we can also use this tool to create wall meshes and edit them.

### Drag & Drop Road Points Creator Tool onto Scene

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/07c76162-deae-4285-86c6-db9232d0a3ad)

Select this object on the scene and enable mesh generation.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/a543b39c-0ce7-4e6e-80af-4c8d4bc54da3)

### Wall Properties 

* **Wall Height**: Edit each created point's height by clicking it and changing its property, or set the default height for newly created points directly in the Main Tool.

* **Wall Type (LEFT/RIGHT)**: Select if you're creating a wall for the left or right side of the track. Players can only collide with one (visible) side of the wall, so creating a left wall side requires setting WALL_LEFT to ensure the wall mesh is visible from the road center.

* **Collider Type (Layer)**: Choose if the mesh collider should be treated as a wall or always respawn colliders.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/a8ee4a75-b14c-440e-8341-f8da8090c16f)

### Start Creating Mesh

To create spline points, click on 'Create/Edit source points'.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/1f0d4f5d-5202-4314-8270-055e72ff0f4a)

Use the Right Mouse button to navigate the camera in the scene view.

**Use Left Mouse Click on the scene to create a point** on the raycasted collider. This tool raycasts the scene to search for a collision, so ensure your ground model has a MeshCollider assigned.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/2d519fa2-1088-430c-a89b-c0ab14e4da28)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/47e7cbf0-4bd9-4296-8aa6-a3c4490bb70d)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/b84449ba-bfbf-4047-9e25-0216f6e5badd)

Press 'Stop Creating Points' to finish creating points.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/4599b397-bba9-4de6-9b8c-6eb317e28ce1)

### Creating Points in Hierarchy (optional)

Although using 'Create/Edit source points' is recommended for placing new points, you might wish to create points without raycast assistance.
When Click-Point-Creation is disabled, you can select the last point in the Hierarchy and press CTRL+D to duplicate it and move it in the scene. 
(The order of points in the Hierarchy determines the spline creation order.)

After duplicating a sphere point, move it to the target position. 

Creating points this way requires ensuring the point is placed at the correct height since raycasting is disabled during manual placement.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/7396ec67-86fe-44c3-be7e-312b4e29e329)
![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/01e69099-2978-415e-b86c-fd2c9f1c86ea)
![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/ec36f8e9-da6d-4272-a5d7-a259b93eb093)

### Editing Points

After placing points, you can move them to adjust their position to match the visual environment borders. You can also change the wall height at the currently selected point.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/9f3e9188-5736-4044-959f-3fce7705a313)
![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/b081099a-7947-4436-a756-f356cb59d123)

# Custom Environment - Ground Colliders
---------------

Add Mesh Colliders to the environment and set the Ground Collider on the ground/race track to enable player driving. Unfortunately, the ground may not always be smooth and might have elements that disrupt driving or cause unintended jumps on road bumps.
If your original mesh has irregular shapes or other elements on the ground that you want to smooth out, we suggest smoothing/editing the ground mesh in external software like Blender. More information on this process will be provided soon.

# Debugging Colliders

Validating all colliders in the environment is crucial to ensure no holes or missing colliders could be exploited by players.
Please check the [Collider Debugging Subpage](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/wiki/TrackCollidersDebug).
