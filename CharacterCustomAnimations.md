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

# Custom Animations - Unity
-----------------

Within the Unity Engine, it's possible to select which exported animations are used with your characters (New animations will then replace the default ones)
