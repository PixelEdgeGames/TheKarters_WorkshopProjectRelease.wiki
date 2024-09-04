# Documentation Work in Progress

This documentation will be updated in the next few days. The information below provides core details to help you use new tools before the complete documentation on Ground Types and hazards is available.

## Table of Contents
- [Example Scene - Mod & Playground](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/wiki/Track-Offroad-Types-&-Hazards#example-scene---mod--playground)
- [Ground Types](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/wiki/Track-Offroad-Types-&-Hazards#ground-types)
- [Hazards - Triggers](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/wiki/Track-Offroad-Types-&-Hazards#hazards---triggers)
  - [Trigger Types](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/wiki/Track-Offroad-Types-&-Hazards#trigger-types)
  - [Trigger Settings](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/wiki/Track-Offroad-Types-&-Hazards#trigger-settings-per-type)
  - [Trigger Command Behavior](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/wiki/Track-Offroad-Types-&-Hazards#trigger-command-behavior)
  - [Configure Trigger & Command Settings](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/wiki/Track-Offroad-Types-&-Hazards#configure-trigger--command-settings)
  - [Advanced Setups & Configurations](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/wiki/Track-Offroad-Types-&-Hazards#advanced-setups--configurations)
- [Animation / Hazard Helpers](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/wiki/Track-Offroad-Types-&-Hazards#animation--hazard-helpers)
  - [Animation Support](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/wiki/Track-Offroad-Types-&-Hazards#animation-support)
  - [Sync Animation to Race Restart](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/wiki/Track-Offroad-Types-&-Hazards#sync-animation-to-race-restart)
  - [Animation Clip - Events at Specific Frame Number](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/wiki/Track-Offroad-Types-&-Hazards#animation-clip---events-at-specific-frame-number-ptk_animationeventshelpercs)
  - [Procedural Animation](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/wiki/Track-Offroad-Types-&-Hazards#procedural-animation)
  - [Roll on Ground - Sphere/Cylinder](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/wiki/Track-Offroad-Types-&-Hazards#roll-on-ground---spherecylinder-ptk_animhelper_rollongroundrotationcs)
  - [Bezier Spline](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/wiki/Track-Offroad-Types-&-Hazards#bezier-spline)
  - [Unity Events](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/wiki/Track-Offroad-Types-&-Hazards#unity-events)
- [Thanks!](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/wiki/Track-Offroad-Types-&-Hazards#thanks)

# Example Scene - Mod & Playground

Please check out the example scene to get an idea of some of the supported logic. This scene will be updated with new effects and examples.

![image](https://github.com/user-attachments/assets/a764065b-fe4e-442e-8f9e-7516f54b80cb)

# Ground Types

To change the ground type from the default to Ice, Snow, or any other type, simply add the 'PTK_GroundType' script to an object with a Collider.

![image](https://github.com/user-attachments/assets/540f72f7-8cc2-40bb-8217-ddfcd5da7e99)

![image](https://github.com/user-attachments/assets/841941a3-4834-45a7-aa1f-92542771df0f)

This script allows you to configure various ground types, effects, friction, and logic behaviors. Below, you can see different settings that you can use.

![image](https://github.com/user-attachments/assets/cd60e8ac-50ed-4859-a0de-b6808294aaff)
![image](https://github.com/user-attachments/assets/a8543813-3758-4294-9793-8dd1e7ca7ca7)
![image](https://github.com/user-attachments/assets/388cd3e8-9716-4a9c-82b2-5eaafaf4da59)

# Hazards - Triggers

ModTriggers are the core of the hazards system functionality. They are designed to give users almost unlimited power in designing amazing hazards and effects on tracks.

Creating a hazard is straightforward—you just need to drag the ModTrigger prefab into the scene and
1. Set the trigger settings for when it should be activated
2. Choose which command behavior action it should execute upon activation.  

Of course, you can create more complex scenarios and configurations too :)

![image](https://github.com/user-attachments/assets/08a4e58f-e974-4241-9ae2-0f8970a8a4f6)

## Trigger Types

There are multiple types of triggers:

1. **Collision Trigger**: Detects Player / Bullet / Player or Bullet collisions. This trigger contains player information, allowing you to execute player commands like Kill Player, Bounce, Heal, and many more. This trigger also has the option of being targeted by weapon bullets.

2. **Player Event Trigger**: Detects player behavior such as Jump, Boost, Weapon use, and more. This trigger also contains data about the player.

3. **Game Events Trigger**: Detects game-related events.

4. **Game Condition Trigger**: Based on game properties like Race Time, etc. You can create multiple conditions directly in the settings.

![image](https://github.com/user-attachments/assets/ce99d22e-f484-4b6d-9922-fbc6d13c2734)


## Trigger Settings Per Type

You can select each created trigger to adjust its settings.

### Player/Weapon Trigger

![image](https://github.com/user-attachments/assets/48295b6b-fe0d-46aa-b3c0-265b37f7b547)
![image](https://github.com/user-attachments/assets/523d3be0-ec3c-4f47-bb09-cc5785447e10)

### Game Variable Condition Trigger Settings

You can create conditions based on game variables like Race Time and many more

![image](https://github.com/user-attachments/assets/976ba61b-a866-4a82-92a7-ce0c83102144)
![image](https://github.com/user-attachments/assets/1fd122df-494f-4a0a-bd78-061c7c80759b)

### Game Events Trigger

![image](https://github.com/user-attachments/assets/03ca33d9-5856-407d-9669-cc81bda6095f)

### Player Events Trigger

This type of trigger will listen to events from players within trigger volume

![image](https://github.com/user-attachments/assets/2c721305-52d4-4c54-bce8-aef0506504e6)

You can use any of the events below

![image](https://github.com/user-attachments/assets/fba826f5-1696-4afa-bfe7-8460b80d9fa9)

## Trigger Command Behavior

When a trigger is detected, the associated commands will be executed. Command Behavior consists of single commands that you can create and edit using the available buttons (image below).

![image](https://github.com/user-attachments/assets/d6b74f65-d837-4f4d-a2ac-0c5db311c5dc)

Select the CommandsBehavior object to add/edit commands.

![image](https://github.com/user-attachments/assets/5575fd14-30e8-471c-9bc7-8e4a6ba37568)

There are multiple types of commands. One of the most powerful is the PlayerLogicEffects command. More effects for this category are coming next week.

![image](https://github.com/user-attachments/assets/660e0ac0-4635-4593-85db-a7c7252f480a)

## Configure Trigger & Command Settings

You can configure whether commands are executed all at once or in a sequence/ping-pong sequence.  

You can also choose to execute behaviors when any trigger is detected or wait for all triggers before sending commands. This is especially useful if you want to pass through TriggerA and TriggerB before enabling TriggerC. There are many combinations possible using these settings.  

Additionally, you can set whether to send commands only once or to allow repeated sending when triggers are detected.

![image](https://github.com/user-attachments/assets/0236c197-7114-4b36-8852-bfd4bf301f07)

## Advanced Setups & Configurations

If you want, you can add more CommandBehaviors or triggers to the ModTrigger prefab instance in the scene. Since you can enable/disable triggers, run animations, enable/disable objects, and have different combinations of execution rules, you can create highly advanced logic and systems. Soon, the example scene and documentation will be updated with more advanced configurations. Keep in mind that a single ModTrigger is powerful enough to allow you to create truly amazing things!

![image](https://github.com/user-attachments/assets/e00ab311-2deb-4ed2-93bb-08e852a8beef)

# Animation / Hazard Helpers

In the project, you can find several helper classes to assist you in creating interesting solutions.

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

Trigger Commands, `PTK_AnimationEventsHelper`, and `SplineEvents` all support UnityEvents. You can use UnityEvents to perform any action not currently supported by the tools (for example, calling `.SetTrigger()` on an Animator object). To add an event, click the '+' button and assign a game object to see the available actions.

![image](https://github.com/user-attachments/assets/b6b44570-5c38-4207-990f-91e2c274027d)

Select Target Type of action and you will see supported functions.

![image](https://github.com/user-attachments/assets/476bbd4c-d587-40a4-ad56-bd637e881fe2)

# Thanks!

This documentation will be updated in the next days. I hope you enjoy the new features — they will be updated and improved as well! :)
