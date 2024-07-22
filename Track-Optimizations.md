# Package Size Optimization - Texture Size Change

When you have your track scene opened, please go to `Windows -> Resource Checker`.

![image](https://github.com/user-attachments/assets/e47c0594-a82f-458d-97f2-51cec05614d6)

A new window will appear where you can see all textures used in the scene. You can click on each texture (or hold `Ctrl` + click to select multiple ones) and change their resolution so the space they occupy on disk will be lower. It is suggested to change the resolution of textures that are taking more than 10MB. Of course, it depends on the model size and the detail you want to have. Small models in the scene don't require high-resolution textures in most cases.

![image](https://github.com/user-attachments/assets/0301ffac-5c90-4a02-85ae-b19ad1d4d575)

In the inspector, you can see all selected textures and you can change the max size to a lower value. 1024 is good for most cases but you can go even lower for small elements in the scene. It is also good idea to keep albedo(diffuse) textures higher resolution and scale down other textures like Normal/Specular and especially Emission textures.

![image](https://github.com/user-attachments/assets/bca88a16-e901-4478-b988-de0f23da2e38)
![image](https://github.com/user-attachments/assets/bf232a2a-3c33-4746-92fb-882bf90f29ac)

Press `Calculate` to see updated values.

![image](https://github.com/user-attachments/assets/5cfbb9e5-e84f-4634-9daf-aa24d58aef51)

# Performance FPS - Vertex Count

Using Resource Checker, you can also verify if any of the 3D models have more than the required vertex count. The maximum vertex count per model should be around 10,000, but of course, that depends on the model's target complexity and detail.

![image](https://github.com/user-attachments/assets/2e0be727-d356-4e01-b8e1-13164f7b2a75)

# Performance FPS - Shadows only for **Single** Directional Light

Navigate to `Window -> Rendering -> Light Explorer` to see all lights in the scene.

![image](https://github.com/user-attachments/assets/3de675a4-f39a-4649-a2d9-320e8a95c183)

Ensure only one light has shadows enabled. This has a huge impact on performance, so it is very important.

![image](https://github.com/user-attachments/assets/bf961bf1-fe9e-49fd-94b5-40d0314a2c55)

# Performance FPS - Static Batching

All non-moving objects should be marked as Static to enable batched rendering for objects that use the same meshes. Select the object and press `Static` in the top right corner of the inspector. You can choose the option to make all child objects static as well.

![image](https://github.com/user-attachments/assets/9a354017-0ed1-41ef-905d-aa9010d988a7)
![image](https://github.com/user-attachments/assets/4477487e-9509-4651-920d-4d778f4f78ea)
