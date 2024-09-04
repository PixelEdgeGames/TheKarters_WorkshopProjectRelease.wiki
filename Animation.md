# Introduction

Creating and using animations is a powerful tool for designing dynamic hazards and effects in your race track. When combined with triggers, animations can produce truly impressive outcomes! To maintain consistency across races, all animations can be synchronized to the Race Restart event. This ensures that each race unfolds in exactly the same way every time. [Learn more about syncing animations to race restart here.](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/wiki/Animation/_edit#sync-animation-to-race-restart)

# Creating Animations

To start creating animations, open the Animation Window:

![Animation Window](https://github.com/user-attachments/assets/c059b10f-0459-4a83-a95b-70917f438c7e)

For a step-by-step guide on making animations, check out the YouTube tutorial below. This video also explains how to create animations that move at a constant speed while looping by setting the animation curve to linear.

[Watch the YouTube Video Tutorial by KetraGames](https://www.youtube.com/watch?v=JVFg9g4f-ME)  
[![image](https://github.com/user-attachments/assets/4bdf9519-ce9b-42c4-8760-6b45e9aa528a)](https://www.youtube.com/watch?v=JVFg9g4f-ME)

**Tip:** You can create multiple animations for a single object and switch between them using the Trigger Command system. This allows you to have various animations play under different conditions.

![Trigger Command System](https://github.com/user-attachments/assets/7d671535-b58c-4fb8-ad31-3c342ccc2807)

Also Read More about Normal (looped animations) and [State-Animations](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/wiki/Animation#state-animations---example-door-openclosed-jumpplatform-updown)

# Sync Animation to Race Restart

To sync an animation with the Race Restart event, add the `PTK_RaceRestart_AnimationSync.cs` script to the game object that has the Animator component. The Animator component is automatically created when you make your first animation clip.

![Animator Component](https://github.com/user-attachments/assets/b58354b8-f8ca-4eb9-aa36-fc08d055f302)

Specify the AnimationClip or BlendTreeName in the Animator that you want to play when the race begins. You can choose to play a specific animation clip on the Race Restart event. Animations will reset during race restart and begin to play when race countdown ends.

![image](https://github.com/user-attachments/assets/b8ea4975-edda-4836-8c27-ed495ba21bea)

# Wrap Mode - Once / Looped

To control whether an animation should loop or play just once, adjust the settings in the AnimationClip. Select the clip and check or uncheck "Loop Time" to change the wrap mode.

![Wrap Mode Settings](https://github.com/user-attachments/assets/fe499acb-e252-43dd-b8ef-9309406aabd2)

# Events on Animation Clip Frames

Sometimes, you might want to trigger specific actions at certain points during an animation, like playing or stopping particle effects, or enabling/disabling colliders or game objects. To do this, add the `PTK_AnimationEventsHelper.cs` component to your Animator object.

![Add Animation Events Helper](https://github.com/user-attachments/assets/609e6d36-a4db-4dad-bc0a-872d68ac332e)

Create a new event and set its ID—this ID will be important for the next steps.

![Set Event ID](https://github.com/user-attachments/assets/5806e919-5d78-4763-a748-489dfd705a5b)

Configure the event action, such as playing a particle effect:

![Configure Event Action](https://github.com/user-attachments/assets/0503f9c8-84c6-4199-8a84-60a9cd511c72)

Then, move to the animation clip and add this event at the desired frame by clicking 'Add Event' 

![Add Event to Animation Clip](https://github.com/user-attachments/assets/1fdabdd5-4ce0-407d-9c47-d259daee183f)

Click on the event in the Inspector and choose the 'TK2_RunAnimationEventID' function. Enter your event name in the argument field.

![Select Event Function](https://github.com/user-attachments/assets/b954424e-4861-492d-8c78-795f5b118cab)
(feel free to move this event on timeline for best position).

# Trigger - Animator Command

You can control and trigger different animations using the Trigger Command Behavior. The trigger has a special command designed for playing animations. 

Add an Animator Command and select a new Animator. Each command can control multiple objects with Animator components.

![Animator Command](https://github.com/user-attachments/assets/c86df550-a5a1-4740-b208-9d247c47d12d)

Assign the Animator object:

![Assign Animator Object](https://github.com/user-attachments/assets/d8deda29-7dde-49ee-8861-47746a28f07f)

Now, you can add the action that you want to trigger on that Animator:

![image](https://github.com/user-attachments/assets/7fbecc91-ec0f-4ba7-b60d-ecb872786c77)

Most of the time, you will use `PlayAnimClip` to play a different animation or `SetFloat` to choose a BlendTree animation clip.

![Animator Action](https://github.com/user-attachments/assets/129b323f-c732-44e2-8ce3-8aba0c1be6f7)


# State Animations
### State Anim Example: Door Open/Closed, JumpPlatform Up/Down

State animations are crucial for elements like gates, jump pads, and similar objects that don't have animations, they just need to move between different states, like "open" and "closed". 

## Why Use State Animations?

Let's say you have an animation for a gate opening, called "Open-Gate". This animation moves the gate from a closed position to an open one. 
If you want to transition back to a "Closed-Gate" animation before "Open-Gate" has finished, things can get messy. The gate would suddenly jump to the fully open position before starting to close, making the animation look unnatural.

To avoid this, you should create state-animation clips. These clips ensure smooth transitions between different states.

## How to Create State Animations

When dealing with objects that don't loop their animations but rather switch between distinct states (like a gate being open or closed), state animations work best. With this approach, transitioning between states is seamless.

Here’s how you do it:
- **Create and edit Animation like normal one**

- **Set the Object State Immediately:** In a state-animation, the object should be set to the target state (like door opened) right from the first frame and remain in that state until the last frame. 
This means if you're animating a "JumpPlatform-Open" state, both the first and last frames of the animation should show the platform in the open state.

- **Edit Child Objects:** You can also animate multiple child objects within the same animation clip. If you want a child object to have a looping animation (like rotating or moving), you can do that. Just remember that blending between states may not always look smooth for these loop-animated child objects.

For example:
- The **"JumpPlatform-Open"** animation should start and end with the platform in the open state, without any movement.
  
  ![JumpPlatform Open](https://github.com/user-attachments/assets/ab37328f-c543-4ef7-ac71-94faf80bc1be)

- The **"JumpPlatform-Closed"** animation should also start and end with the platform in the closed state.

  ![JumpPlatform Closed](https://github.com/user-attachments/assets/43fb5808-57a7-42c6-981a-00ed31aad84b)

This way, switching (playing) between open and closed animations will be seamless and smooth.

## Controlling Animation Speed

You can control how fast the animation transitions from one state to another by adjusting the animation clip length:

- **Instant Transition:** A transition length of 0.005 means the object will switch states almost instantly.

- **Short Transition:** If you set the transition length to 0.3 , it will take 0.5 seconds for the animation to switch states, creating a smooth transition.
  
- **Slow Transition:** Setting the transition to 5 seconds will cause the platform to open very slowly, creating a different effect.

  ![Animation Speed Control](https://github.com/user-attachments/assets/1c8564e7-12c6-4cda-b4c0-5ca33ae461f3)


# Advanced - Animator

In most cases, using `PlayAnimationClip` is all you need to create various interactions and animations—about 99% of the time, this method will cover all your basic animation needs. 

However, if you want to create more complex animations or actions, the modding tools offer support for custom Animator controllers. These controllers allow you to use advanced features like:

- **Floats:** Variables that can change continuously and influence the animation based on their values.
- **Triggers:** Events that start an animation when a specific condition is met.
- **Blend Trees:** Tools for smoothly blending between multiple animations based on input, like transitioning from walking to running.

These features can help you create sophisticated animations that respond dynamically to different situations.

While the details of using the Animator—such as setting up transitions, configuring parameters, and working with blend trees—are beyond the scope of this documentation, don't hesitate to explore these advanced topics to enhance your animation skills in the future! 😊
