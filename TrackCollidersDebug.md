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