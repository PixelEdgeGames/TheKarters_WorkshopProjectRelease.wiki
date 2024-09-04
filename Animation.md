# Introduction

Creating and using animations is one of the most powerful tool in creating hazards. Combined with triggers you can make truly amazing effects!
All animations can be synchronized to Race Restart event ( [Details Below](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/wiki/Animation/_edit#sync-animation-to-race-restart) ) to ensure each race will be exactly the same.


# Creating Animations

Open the Animation Window.

![image](https://github.com/user-attachments/assets/c059b10f-0459-4a83-a95b-70917f438c7e)

Please refer to YouTube Animation Clip tutorial below to learn how to make animations. 

**Tip:** When creating track hazards, you may want to make an animation that moves at a constant speed while looping. The video also provides information on how to achieve this by changing the curve to linear

[Youtube Video](https://www.youtube.com/watch?v=JVFg9g4f-ME)
[![image](https://github.com/user-attachments/assets/c939fa32-d5f4-4b3c-b1db-456f591a8adc)](https://www.youtube.com/watch?v=JVFg9g4f-ME)

keep in mind you can create more than one animation for a single object and play different animations using the Trigger Command system.
![image](https://github.com/user-attachments/assets/7d671535-b58c-4fb8-ad31-3c342ccc2807)

# Sync Animation to Race Restart

Add the `PTK_RaceRestart_AnimationSync.cs` script to game object with Animator component 
(Animator component is created automatically with first created animation clip).

![image](https://github.com/user-attachments/assets/b58354b8-f8ca-4eb9-aa36-fc08d055f302)

Please specify AnimationClip or BlendTreeName in Animator that you want to play when race begin.

You can choose to play specific Animation Clip on RaceRestart event or play specific BlendTree (use blend tree name)

![image](https://github.com/user-attachments/assets/985d220c-e80a-4b84-b7cd-4370b90ba5d4)

# Wrap Mode - Once / Looped

You can set if the animation should be looped or not via AnimationClip Settings. 
Select Clip and check/uncheck Loop Time to change wrap mode

![image](https://github.com/user-attachments/assets/fe499acb-e252-43dd-b8ef-9309406aabd2)
 
# Events Invoke on Animation Clip Frame

Sometimes when you are creating animation for your object you may want to perform specific action in specific moment like playing/stopping particles or enabling/disabling collider/game object.

To do that please add PTK_AnimationEventsHelper.cs component to your Animator object

![image](https://github.com/user-attachments/assets/609e6d36-a4db-4dad-bc0a-872d68ac332e)

Add new event and set this event ID (**this ID is important, we will use it in next step**)

![image](https://github.com/user-attachments/assets/5806e919-5d78-4763-a748-489dfd705a5b)

Configure event action ( for example play particle)

![image](https://github.com/user-attachments/assets/0503f9c8-84c6-4199-8a84-60a9cd511c72)

Now you can move to animation clip and call this event at specific frame. Click on 'Add Event'

![image](https://github.com/user-attachments/assets/1fdabdd5-4ce0-407d-9c47-d259daee183f)

Click on event and in Inspector you can chose 'TK2_RunAnimationEventID' function. Select that function and write your event name in the argument.

![image](https://github.com/user-attachments/assets/b954424e-4861-492d-8c78-795f5b118cab)

### Trigger - Animator Command

You can control and play different object animations using Trigger Command Behaviour.
Trigger has a special command dedicated to playing animation. 

Add Animator Command and add new Animator. 
Each command can manage multiple objects with Animator.

![image](https://github.com/user-attachments/assets/c86df550-a5a1-4740-b208-9d247c47d12d)
Assign Animator Object

![image](https://github.com/user-attachments/assets/d8deda29-7dde-49ee-8861-47746a28f07f)

Now you can add action that you want to trigger on that animator.

![image](https://github.com/user-attachments/assets/ba1c2fef-076d-4076-a8d8-b58953d8d49e)
![image](https://github.com/user-attachments/assets/129b323f-c732-44e2-8ce3-8aba0c1be6f7)

Most of the time you will select PlayAnimClip to play another animation or SetFloat to chose BlendTree animation clip

