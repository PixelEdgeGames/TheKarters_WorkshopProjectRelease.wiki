# Why do we need to remove vehicle suspension & wheels?

We need to remove these meshes from the model because suspension 3D model and its behaviour is configured inside Unity project. In Unity project you will be able to configure springs and other elements that will connect vehicle body to wheel. You can use suspension 3D models provided by game but also you can use parts of the suspension 3D models from the original vehicle. You will need to export these elements as separate 3D models and put them inside suspension configuration. 

You can see how to configure suspension in Unity using this link : (Unity Vehicle Suspension Setup)[https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/wiki/VehicleSuspension]

We also need to remove 3D wheels meshes because they are dynamically created inside the game and they should not be included in vehicle.
