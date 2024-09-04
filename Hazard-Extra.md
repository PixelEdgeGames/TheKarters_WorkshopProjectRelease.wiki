# Animation / Hazard Helpers

In the project, you can find several helper classes to assist you in creating interesting solutions.

### Procedural Animation 
(`PTK_ProceduralAnimSynced.cs`) - Local Position & Local Rotation

This script allows for the easy creation of simple animations, enabling objects to move or rotate. It is automatically synced to race restart.
Movement and Rotation is performed in local space. It is best to parent target object to another and set local position and rotation of the one with the script to 0,0,0

![image](https://github.com/user-attachments/assets/9c86d334-d709-4a04-9f4d-0dc70d5cff7c)

### Roll on Ground - Sphere/Cylinder (`PTK_AnimHelper_RollOnGroundRotation.cs`)

This script automatically rotates objects based on the distance moved. It is particularly helpful for sphere/cylinder obstacles.

![image](https://github.com/user-attachments/assets/3568a69d-a4ce-4662-83a6-feceac2fefde)

### Bezier Spline

In the project, you will also find a Bezier Spline solution that allows you to move objects along a path. This method can sometimes be much easier than creating an AnimationClip. To use it, simply drag and drop the Bezier Spline onto the scene.

![image](https://github.com/user-attachments/assets/63c18429-dc4a-4fe3-98c0-426928d5bfdb)

You can manipulate the entire spline, adjust control points (click to select), or move anchor points (click on the yellow sphere and drag).

![image](https://github.com/user-attachments/assets/06ad4f1c-8698-4192-b8ba-1e03a74d5880)

To add a new point, select an existing point and click 'Add Point.' You can also change the settings to make the spline loop.

![image](https://github.com/user-attachments/assets/5e383e81-d297-45d4-be6f-85d1bc8183b8)

Press 'Add Follower' to assign an object that should move along the spline.

![image](https://github.com/user-attachments/assets/b8ea74c6-4ce0-4cc0-85f0-d0fe48d73d2e)

You can also add events to the spline—these events will be triggered when a game object moves through the specified point.

![image](https://github.com/user-attachments/assets/a5c2edab-106f-407a-86a3-592da67d2f16)

Events can be activated when any follower moves through the point, or you can specify that only certain objects will trigger the event.

![image](https://github.com/user-attachments/assets/e719699b-d24d-44a8-8b3f-45b1b6982468)

### Unity Events

Trigger Commands, `PTK_AnimationEventsHelper`, `SplineEvents` and 'Trigger Animator Commands (inside trigger)' all support UnityEvents. You can use UnityEvents to perform any action not currently supported by the tools (for example, calling `.SetTrigger()` on an Animator object). To add an event, click the '+' button and assign a game object to see the available actions.

![image](https://github.com/user-attachments/assets/b6b44570-5c38-4207-990f-91e2c274027d)

Select Target Type of action and you will see supported functions.

![image](https://github.com/user-attachments/assets/476bbd4c-d587-40a4-ad56-bd637e881fe2)
