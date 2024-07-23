# Interface and Rig Layers
-----------------

In the "Rig Layers" tab you can see 2 separate, almost identical sections labeled "Animation Rig" and "Puppet Rig" respectively. This is because the character tool is actually made up of 2 separate rigs. Each of them has its own purpose and performs a specific function.

![obraz](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/79153211/f0fd51ef-a0f8-47c7-9d47-f25cc1db1f04)

### 1. Animation Rig
This is main skeleton responsible for handling animations. This rig never changes, always maintains the same proportions and should not be edited in any way. Due to the way blender stores and saves animation data, all actions in the file are created with this rig's proportions in mind. If you want to edit existing animations, use this rig. All animations created using bones from this group will also be usable on different characters created with this tool.

### 2. Puppet Rig
If you edited the rig to fit your character's proportions in the previous steps using the provided tools, you will see that the second rig - called "Puppet Rig" - is the actual skeleton you created. This rig has no fixed settings and should always be adjusted to the proportions of the character you're currently creating. It can also be edited at any time in "Edit Rig" mode. On default settings bones in this rig are locked and cannot be moved or manipulated in any other way. This is because by default its function is to mimic the movements of the "Animation Rig", translating the movements of the first rig to your character's proportions. However, if for some reason you don't want to use "Animation Rig" to create or edit animations, it is possible to create animations using this rig as well. "Puppet Rig" has 2 additional settings allowing you to control its behavior.

![obraz](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/79153211/ad3cd403-c13d-4778-8f8c-a30c62ed6994)

* **Puppet Mode** - enabled by default, this switch is responsible for the mode that Puppet Rig is in. When enabled, the bones in the generated skeleton are locked and the entire rig mimics the movements of the "Animation Rig". Disabling this option will cause the generated rig to stop mimicking the movements of the main skeleton and unlock the ability for the user to move its bones freely.
* **In Kart** - option only available if "Puppet Mode" is enabled. Different animations require different settings, therefore in this tool character animations are divided into 2 types: standard (e.g. when the character stands in the menu) and actions when the character sits in the kart. When this option is enabled, additional settings are taken into account in addition to the character's proportions to help properly position the your character in relation to the kart.

# Editing existing animations
-----------------

As mentioned above, all animations in the tool are created using "Animation Rig". This means that you also need to use this rig to edit them. Go to the "Animation" tab at the top of the screen, or customize your workspace to have access to Blender's built-in animation tools.

![obraz](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/79153211/69b10c1b-f2e6-4e7d-a3e3-566d0b8dbdf1)

In the "Animation" tab you will see the "Action Editor" window at the bottom of the screen. This is where all the animations included in the file are available. After expanding the list, you can select any animation to test it on your character.

![obraz](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/79153211/24df0d43-e6f3-4140-a09a-bcc103d7eda5)

If you have selected bones from "Animation Rig" you will see that when selecting any animation in the window at the bottom animation frames appear. If after selecting a bone in a given animation you see its name and white dots in the timeline it means that the given bone is animated.

![obraz](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/79153211/1703377a-b220-4f44-8280-90bf4bffd92e)

For comparison, when you select the bones from the "Puppet Rig" you can see that no animation frames appear on the timeline below. This means that the bones from this rig do not have any animations that can be edited. The only bone that appears in the window below in the case of a generated rig is "SWITCH-InKart". For reasons explained earlier, the state of this switch is saved in each animation so that the character behaves correctly when sitting in a kart.

![obraz](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/79153211/da94b856-542e-4aa7-8e8f-d47ca58d6e38)

# Creating new animations
-----------------

Currently, it is not possible to add completely new animations to the list that are not previously defined in the tool. However, it is possible to create new animations and replace existing ones.

### Custom animations: "Animation Rig"
One way is to use "Animation Rig". All you have to do is select the frames visible in the Action Editor and delete them. To do this, hover over the timeline with the animation data, press "A" to select everything, and then delete with the Delete button. This will clear the animation data from a given shot and give you an empty shot in which you can create your own animation. Animations created with "Animation Rig" can be freely used on other characters created with this tool, so if you want to maintain maximum compatibility, or use your animations on other characters - use this rig.

### Custom animations: "Puppet Rig"
If you want to create animations using a rig you've generated, you can do that too. However, remember that animations created using "Puppet Rig" will only work correctly on the character they were created for. To start creating animations with this rig, simply activate its layers in the "Rig Layers" tab. 

![obraz](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/79153211/9fd802a4-da6d-4cdd-ad3c-af1f78f72274)

Next, make sure the "Puppet Mode" switch is off. This will disable all dependencies and bindings to the first rig, leaving you free to animate using the skeleton you generated.

![obraz](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/79153211/211f4cdb-4b47-43eb-b382-1048540c0590)

To be sure, after switching the above switch to "OFF" press "I" to save its state in the current animation. From this point on you can animate your character using the "Puppet Rig" in exactly the same way you would do it with the "Animation Rig".

# Rules and requirements for specific types of animations
-----------------

In The Karters, animations are divided into several categories. Each of these categories has different, specific requirements for the construction of animations, but also limitations that must be kept in mind. Below you will find step-by-step instructions that will explain the rules behind each of the animations available in the game.

## 1. Regular animations

The first type of animation is the basic animation. They don't have any specific, difficult requirements, and are the easiest to explain. The best example of this category is the Driving_idle animation - probably the most cliched action of all available in the game.
All animations of this type are looped, so the first and last frames must always be exactly the same. Since The Karters is a racing game, the default pose of the character is a seated pose in the kart. This pose should be at the beginning and end of every animation of this category. In the rest of this document, this pose will be called `Default_driving_pose`.

![obraz](https://github.com/user-attachments/assets/df3fe45d-23e0-4a2c-af44-2f968078dc7c)

There are no strict, technical requirements for the length of animations in this category. However, it is worth considering the context of each action being created. For example, although an overtaking animation can theoretically last 5 seconds, in practice maybe it will be better to make it shorter so as not to disrupt the pace of the game's action ;)

## 2. Steering animations

The next type of action is steering animations. Unlike regular animations, these are governed by strictly defined rules. First of all - you can't change their length, because the frame number is strictly related to the reaction of the character in the game. Let's take the `Turning_left_right` animation as an example.

![obraz](https://github.com/user-attachments/assets/37c71472-47c7-4fd5-ba92-482696e73598)

The name itself indicates a certain structure of this animation, suggesting that the first frames are responsible for the character's pose during a maximum turn to the left, and the last ones - for the pose of a maximum turn to the right. And that's exactly what it is. Middle frame no. 5 is the default pose of the character sitting in the kart – `Default_driving_pose`, mentioned earlier. From this point, going towards frame 0 defines the pose of the character when turning left, where frame 0 is the extreme pose during the maximum left turn. Similarly, going the other way, frame 10 defines the maximum lean of the character when turning right.

![obraz](https://github.com/user-attachments/assets/08b1d85f-e574-4df5-8d34-9830a886169d)
![obraz](https://github.com/user-attachments/assets/1a9cee9e-9364-468e-8315-6612c4577c8b)

Exactly the same rules apply to the `Drift_left_right` and `Reverse_turning_left_right` animations.

A slightly different animation from the rest in this category is called `Transition_to_reverse`. As the name suggests, it acts as a transition between the `Driving_idle` and `Reverse_idle` animations. In this case, the first frame of the animation is the `Default_driving_pose`. The last frame is the character's default pose when reversing. The same pose should be the first and last frame of the `Reverse_idle` animation.

![obraz](https://github.com/user-attachments/assets/3fde98b1-e64f-49df-888e-a7a4da389d42)

## 3. Items-related animations

Items animations are probably the most complicated category of all of the groups. Almost every animation for a given weapon follows slightly different rules and guidelines. In addition, this group of animations is divided into separate animations for the character and separate animations for the item.
If a given animation has a counterpart for both a character and an item, both animations must have exactly the same number of frames.

### Items-related animations – Character

Almost every weapon has 4 character animations assigned to it - catch, idle, shot and ThrowAway. Their names speak for themselves in terms of function, but technically they are different from each other. Therefore, when creating each of them, different principles must be kept in mind.

**Held weapons**

The following instructions apply to items: Hammer, Bazooka, Shotgun, PoisonGun, MiniGun, SpawnButton, PortalGun, TeslaGun.
The bazooka animation set will be used as an example in this case.

* Bazooka_catch - all item catching animations start with `Default_driving_pose`. The last frame of this animation is the pose of holding the item. From now on we will call it `Item_holding_pose`. In this animation the character and the item are not connected in any way.
* Bazooka_idle - similar to regular Idle, this animation should start and end in exactly the same pose. In this case, however, the starting and ending frames of the animation are `Item_holding_pose`. In this animation, the weapon should be parented to the character whole time.
* Bazooka_shot - starts and ends with the `Item_holding_pose` frame. The weapon should be parented to the character's hand throughout the whole animation.
* Bazooka_ThrowAway - in a way it's a reverse version of the Bazooka_catch animation. It starts with the `Item_holding_pose` and ends with the `Default_driving_pose`. Similar to `Bazooka_catch`, the item and character should not be connected to each other in any way throughout the animation.

**Mounted weapons**

The following instructions apply to items: Boost, Shield, TeslaShield, HomingMissile.
The boost animation set will be used as an example in this case.

* Boost_catch – starts and ends in `Default_driving_pose`. In this animation item should not be parented to the character model.
* Boost_ThrowAway – the same as catching animation. Starts and ends in `Default_driving_pose`. Character and item models are not parented to each other.

### Items-related animations – Items

Most (but not all) character animations have a corresponding weapon/item animation. Animations for item objects are marked with the prefix `Item_` at the beginning of the name. This way they can be distinguished from animations intended for characters.

**Held weapons**

The following instructions apply to items: Hammer, Bazooka, Shotgun, PoisonGun, MiniGun, SpawnButton, PortalGun, TeslaGun.
The bazooka animation set will be used as an example in this case.

* Item_Bazooka_catch - there is no rule as to how this animation should start, so it is completely up to you. In the example animations, objects "appear" next to the character, but they can also fall from the sky, be pulled out of a hat, etc. So the beginning of this animation depends entirely on your idea. The end of the animation is important though - in the last frame the item must be in the `Item_holding_pose` position. In this animation the character and weapon model are not parented to each other in any way.
* Item_bazooka_default - this action is only one frame long, so it's more a pose more than an animation, but finding that pose can be quite tricky. Basically `Item_Bazooka_default` is the default, global position of the weapon model, relative to the character, when it is in `Default_driving_pose`. First, set your character's active animation to `Bazooka_catch`. On the weapon model, set the active animation to `Item_Bazooka_catch`. Both animations should be exactly the same length. Set the active frame to the last frame of the previously selected animations. In the case of the sample animations, this is frame 40. Now your character and weapon should be in the weapon holding pose, which we called `Item_holding_pose` earlier. With this pose active, select the weapon model skeleton, then parent it to the character's hand. With the default skeleton, weapons are parented to the Hand R bone. On the weapon model skeleton, set (or create) the active animation to `Item_Bazooka_default`. Then set the active animation frame to 0. This will cause your character to position itself in the `Default_driving_pose`. Now, select your weapon skeleton again, press alt+P, and select "Clear and Keep Transformation". This will make the weapon model separate from the character, but still remain in the position it was in before. With your weapon skeleton selected, press "I" to save the active weapon pose to the Item_Bazooka_default animation. Congratulations, you have found the global weapon position relative to the default character pose!
* Item_Bazooka_idle - if you want to edit or create this animation keep in mind that when it plays in game, the weapon is parented to the character at all times. Therefore, when creating it, it is best if you first parent your weapon model to your character's hand. In the case of the example character, all weapons are parented to the Hand R bone. The idle animation, similarly to the character animation, is looped, so it should start and end in `Item_holding_pose`.
* Item_Bazooka_shot - as with idle, the weapon is constantly paired to the character's hand while this animation is playing. It should also start and end in `Item_holding_pose`.
* Item_Bazooka_ThrowAway - an inverted version of the catch animation, following similar principles. The weapon and character are not parented to each other. The beginning of the animation is `Item_holding_pose`, and the end - in the case of weapons -  is completely up to you. In the case of the example animations, the thrown item simply disappears. Just remember that the character and item animations should be the same length.

**Mounted weapons**

The following instructions apply to items: Boost, Shield, TeslaShield, HomingMissile.
The boost animation set will be used as an example in this case.

* Item_Boost_catch - this animation, like all other catch animations for items, has no rule as to how it should start. Regardless of what the animation will look like, it is important that it must end with a pose, which from now on we will call `Mounted_item_pose`. In short, this means that the item is placed on the back platform of the kart. In this animation, the character and the weapon are not parented to each other.
* Item_Boost_default - as with held weapons, it's basically a pose, not an animation. It only has one frame. The item should be in the `Mounted_item_pose` position mentioned earlier.
* Item_Boost_idle - this animation can be as long as you want. Please note that it will play in place, however, and the item should be placed on the rear platform of the vehicle at all times.
* Item_Boost_ThrowAway - the first frame of this action is `Mounted_item_pose`. However, there is no rule as to how this animation should end. In the example animations, the character turns and throws the mounted item from the platform, which disappears as it flies away. It is important that the animation of the character and item have the same length, the rest is up to you.

## 4. Weapons targeting

The last category is weapons targeting. It is divided into 2 groups, each with 6 animations. This category, however, is very technical and follows very strict rules, so there is quite little margin of freedom in these animations. The groups mentioned are **WeaponSmall** and **WeaponBig**. They both follow exactly the same set of rules, but they differ in their application. For clarity, below are lists of weapons belonging to each group.

WeaponBig: Bazooka, Minigun
WeaponSmall: Shotgun, PoisonGun, PortalGun, TeslaGun

Each weapon in a given group should have exactly the same `Item_holding_pose`, otherwise targeting system won’t work properly. In the example set of animations, weapons from the **WeaponBig** group are held on the shoulder, and weapons from the **WeaponSmall** group are held in the arm stretched forward in front of the character.

Shotgun from the **WeaponSmall** group will be used as an example.

We'll start with the `WeaponSmall_pose_(0)` animation. First, let's discuss the names of the animations in this category. As I already mentioned, the animations are divided into 2 groups depending on the weapons they should fit. This is what the first part of the name indicates. However, at the end there is a number entered in brackets. It represents the angle at which the character is aiming up or down in each of these animations. For example, `WeaponSmall_pose_(20up)` is responsible for aiming at an angle of 20 degrees up, and `WeaponSmall_pose_(50down)` - at an angle of 50 degrees down.

[screenshot/s]

Each of these shots has exactly 5 frames, from 0 to 4. In the case of the `WeaponSmall_pose_(0)` animation, the middle frame number 2 is the Item_holding_pose discussed earlier. This means that in the middle frame the character should aim directly ahead, without any upward or sideward offset. Perfectly ahead.

![obraz](https://github.com/user-attachments/assets/408f686c-6b7b-450b-90d7-1e531c1bb4b0)

Similar to the turning animation, the leftmost frame (0 in this case) represents a character aiming a perfect 90 degrees to the left, and the far right (4 in this case) a character aiming a perfect 90 degrees to the right. Similarly, the frames between these extreme poses and frame number 2 should represent aiming at a perfect 45-degree angle. So frame number 1 - aiming at 45 degrees to the left, and frame number 3 - aiming at 45 degrees to the right. Remember that there cannot be any upward or downward offset in any of these poses. The weapon should stay on the same plane in all frames.

![obraz](https://github.com/user-attachments/assets/85def157-37ab-46f9-a364-282401827aec)

Once you have successfully defined all 5 poses, the last thing left to do is to change the form of frame interpolation. With the `WeaponSmall_pose_(0)` animation active, go to the Graph Editor. Select all your frames and then press "T".

![obraz](https://github.com/user-attachments/assets/59cb6dd5-d355-4125-9f9e-21e51875c475)
![obraz](https://github.com/user-attachments/assets/26e6c646-94ef-4f10-8b22-74c4ae012a38)

A window for selecting the frame interpolation method will appear. Select "Linear". Thanks to this, all intermediate forms of defined poses will be exactly what we need in aiming animations.

Congratulations, you've created your first set of weapons aiming poses!

All the rest of aiming/targeting poses are created in exactly the same way, but as an example I will briefly discuss `WeaponsSmall_pose_(20up)`. Similarly to the previous example, we will start from frame number 2. The character should aim perfectly forward, with the difference that this time with an offset of 20 degrees up.

The same applies to extreme frames 0 and 4, but also to the poses between them. At frame 0 the character should aim perfectly at 90 degrees to the left, but in the case of the `WeaponSmall_pose_(20up)` animation we add an offset of 20 degrees up. Similarly, frame 4 is aimed at 90 degrees to the right, with an additional offset of 20 degrees up.

![obraz](https://github.com/user-attachments/assets/05eef789-b5c0-4ecc-9fb4-97ef0ea44f9a)

The same rules apply to all other animations. For example, in the `WeaponSmall_pose_(50down)` animation, the character in frame 2 is aiming perfectly forward, but 50 degrees down. In frame 0 at a perfect 90 degree angle to the left, but with an additional offset of 50 degrees down. And so on.

![obraz](https://github.com/user-attachments/assets/2cba280e-9d3e-4245-98ae-96fd409e9ce6)

# Custom Animations - Unity
-----------------

Within the Unity Engine, it's possible to select which exported animations are used with your characters (New animations will then replace the default ones)
