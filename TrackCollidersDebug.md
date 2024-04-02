# Debugging Colliders
---------------

Colliders are very important for the game. They can change how players experience the game and also affect the chances of exploiting the track. It's crucial to make sure there are no areas without colliders. The race track environment should be completely covered by colliders so players don't fall into empty spaces and keep falling without being respawned.

By using PixelTools->EnviroTools->Enviro Colliders Preview, you can access a special tool to check and see colliders in the scene:
* Hide all the environment and only show colliders with Collider Layers set (you will notice empty spaces in the environment where a collider with a layer is missing).
* Switch the visibility of extra colliders (meshes with collider materials assigned) on or off - this lets you hide or show meshes meant only for collision.
* Fix meshes with a collider assigned BUT without one of the Collider layers set.
* Fix meshes with a Layer assigned BUT missing colliders.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/f8dda1b1-be0f-4c82-b4d8-88742e66d9c2)


### Display Only Colliders (hide everything else)
---------------

Using the 'View Enviro Colliders' tool hides all environmental models not assigned a collider layer (ground collider/wall collider/flat respawn/always respawn). This helps find places in the environment without colliders or not yet assigned layers.

For example, the road below has a collider, but we forgot to set its layer to 'Ground Collider'. After activating the debug view, we see that the road disappears because its Layer is set to 'Default' and not one of the Collider Layers:

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/82e6274d-d73a-4da6-abc7-160ff9329cfd)

After changing the road Layer to Ground Collider, it's visible in the debug view. Now we know vehicles can drive on the road.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/4966ef32-b778-440d-b931-1a5f14639e6d)

### Toggle Extra Colliders Visibility
---------------

If you've assigned Colliding Material to a mesh, you can also easily switch their visibility in the game with the tool. 

This is useful because these meshes aren't seen by players - they're only for collisions. This button lets you quickly turn their visibility on and off, ensuring you see all collision meshes in the scene.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/c798ad75-c9c7-4e0e-93de-135c508fc53f)

### Missing Colliders / Missing Layers Info
---------------

The tool also shows a list of objects missing colliders or the right layers. You can quickly click on a problematic object to locate it in the hierarchy and solve one of two issues:

1. Objects with the correct LAYER but MISSING COLLIDER. You likely forgot to add a MeshCollider to this mesh. 

2. Objects with a Collider but MISSING LAYER. You likely forgot to set the correct layer.

Click on the element shown in the Window to find the object in the Hierarchy.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/05e386f4-9217-4618-9199-2bcd9f204f2d)

After adding a MeshCollider to (1) and setting the Layer in (2), both error messages disappear.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/86a5fe15-2e75-42d6-9478-5d435b4ae56e)
