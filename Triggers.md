# Hazards - Triggers

ModTriggers are the core of the hazards system functionality. They are designed to give users almost unlimited power in designing amazing hazards and effects on tracks.

Creating a hazard is straightforward—you just need to drag the ModTrigger prefab into the scene.

ModTrigger Contains:

**1. Trigger** - Set the trigger settings for when it should be activated

**2. Command Behaviour** - Choose which command/action ModTrigger should execute upon activation.  

**3. Settings** - when the trigger should invoke commands and in which order

Of course, you can use multiple triggers and command behaviors to create more complex scenarios and configurations:)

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

There are multiple types of commands. One of the most powerful is the PlayerLogicEffects command.

![image](https://github.com/user-attachments/assets/660e0ac0-4635-4593-85db-a7c7252f480a)

Animations Command - dedicated to managing Animations

![image](https://github.com/user-attachments/assets/67cdd9a3-dbfc-4d48-b002-cf581c2298e5)

Custom Commands - You can use UnityEvents to perform any action not currently supported by the tools (for example, calling function from Timeline object). To add an event, click the '+' button and assign a game object to see the available actions.

![image](https://github.com/user-attachments/assets/661fbb6a-665d-43af-8c85-719321435986)

## Configure Trigger & Command Settings

You can configure whether commands are executed all at once or in a sequence/ping-pong sequence.  

You can also choose to execute behaviors when any trigger is detected or wait for all triggers before sending commands. This is especially useful if you want to pass through TriggerA and TriggerB before enabling TriggerC. There are many combinations possible using these settings.  

Additionally, you can set whether to send commands only once or to allow repeated sending when triggers are detected.

![image](https://github.com/user-attachments/assets/0236c197-7114-4b36-8852-bfd4bf301f07)

## Advanced Setups & Configurations

If you want, you can add more CommandBehaviors or triggers to the ModTrigger prefab instance in the scene. Since you can enable/disable triggers, run animations, enable/disable objects, and have different combinations of execution rules, you can create highly advanced logic and systems. Soon, the example scene and documentation will be updated with more advanced configurations. Keep in mind that a single ModTrigger is powerful enough to allow you to create truly amazing things!

![image](https://github.com/user-attachments/assets/e00ab311-2deb-4ed2-93bb-08e852a8beef)