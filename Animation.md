### Animation Support

Open the Animation Window.

![image](https://github.com/user-attachments/assets/e4c371a4-8fe1-41d9-a591-cb10e6fdfee7)
![image](https://github.com/user-attachments/assets/c059b10f-0459-4a83-a95b-70917f438c7e)

Use "Create Clip" and save the clip file in one of the directories.

![image](https://github.com/user-attachments/assets/cb78682e-443e-4563-9766-7e325f941a51)

Please refer to YouTube Animation Clip tutorials to learn how to make animations. You can create multiple animations for single object and play different animations using Trigger Command system.

[Youtube Video](https://www.youtube.com/watch?v=JVFg9g4f-ME)
[![image](https://github.com/user-attachments/assets/1122fa40-8373-4476-aef0-3b9177003822)](https://www.youtube.com/watch?v=JVFg9g4f-ME)

### Sync Animation to Race Restart

Add the `PTK_RaceRestart_AnimationSync.cs` script. You can choose to play specific Animation Clip on RaceRestart event or play specific BlendTree (use blend tree name)

![image](https://github.com/user-attachments/assets/985d220c-e80a-4b84-b7cd-4370b90ba5d4)

### Wrap Mode - Once / Looped

You can set if the animation should be looped or not via AnimationClip Settings. 
Select Clip and check/uncheck Loop Time to change wrap mode

![image](https://github.com/user-attachments/assets/fe499acb-e252-43dd-b8ef-9309406aabd2)
 
### Trigger - Animator Command

Trigger has aspecial command dedicated to playing animation. Add Animator Command and add new Animator. 
Each command can manage multiple objects with Animator.

![image](https://github.com/user-attachments/assets/c86df550-a5a1-4740-b208-9d247c47d12d)
Assign Animator Object

![image](https://github.com/user-attachments/assets/d8deda29-7dde-49ee-8861-47746a28f07f)

Now you can add action that you want to trigger on that animator.

![image](https://github.com/user-attachments/assets/289a02ff-da17-4f59-af01-1cec1395ec47)
![image](https://github.com/user-attachments/assets/129b323f-c732-44e2-8ce3-8aba0c1be6f7)