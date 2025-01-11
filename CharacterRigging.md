# Custom Characters – Rigging

-----------------
Each character possesses unique proportions and sizes. 
Using this tool, you will align the default game skeleton with your custom characters by positioning the bones for the head, body, arms, and legs correctly.

Before you start, please make sure that your character is the right size by comparing it to the `ExampleCharacter` model and `ExampleKart` model.

![obraz](https://github.com/user-attachments/assets/b6d0f6a6-5144-48c6-a310-c822a08e157a)

By default, the tool also contains reference sizes of official character from The Karters. You can use them to see what size your character is compared to these characters.

![obraz](https://github.com/user-attachments/assets/f53548e9-5821-474a-aa57-0a2f7ae8ed84)

------------
### 1. Edit Rig

To start editing the rig to suit your character's proportions, select the "Edit Rig" option located in the "Rig Tools" tab. Selecting this option will take you to a special rig editing mode.

![obraz](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/79153211/acd54c5a-6041-490b-87da-239bbe2d3d6d)

------------
### 2. Navigation

 * Camera Navigation:
   * Push the Middle Mouse Button - rotate around the object.
   * Scroll the Mouse - zoom in/out.
   * Shift + Middle Mouse Button - pan the camera left/right and up/down.
 * Bones Selection:
   * Left Mouse Click - select a bone.
   * Press and hold Left Mouse Button and drag - select multiple bones.
 * Focus/Orbit Around Selected:
   * Press '.' on the numeric keyboard.
 * View Navigation:
   * Click the X/Y/Z buttons for front/side/top aligned views. Ensure the rig is aligned from all these perspectives for optimal results.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/4e40b9ec-344c-4bbc-998a-c95dd749024b)

* To select bones, use the Left Mouse Click. 
* To select multiple bones, hold Shift and Click, or press and hold the Left Mouse button.
* For marking multiple bones, use the B or C shortcut.
   * Press B to activate the standard selection tool.
   * Press C to activate the brush-style selection tool.
   * Press and hold the Left Mouse button to select multiple bones.
   * Rotate the camera to ensure all desired bones are selected (it's easy to miss some hand fingers). Press B or C to restart the selection process if necessary.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/a360af57-16b6-4046-bdc2-f64aaae2fb8e)

------------
### 3. Transforming Bones

For convenience, you can change the transformation mode to one of those available in Blender, e.g. World Space or Normal Space. You can also try to change the pivot settings so that it appears in the middle of the curren selection (Median Point), or e.g. at a point of your choice (3D Cursor). Check out the different settings to find out which one works best for you.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/3c4e9fbe-0a89-439d-85e8-c5bd20b45dd4)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/f8aee7f6-324a-473e-a53c-2ebe85ef0bca)

To move bones, press and hold the small white circle. Alternatively, you can use shortcuts:
* G - move your bones.
* R - rotate
* S - scale

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/8af58595-3f8b-43ec-812a-7722b735ab62)

------------
### 4. Basic rig settings

Before you start adjusting the rig to your character's proportions, pay attention to the panel on the right side of the 3D view. In Rig Edit mode, a number of settings are available to help you match the skeleton to the needs of the character you are creating. Below we will discuss all of them one by one.

![obraz](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/79153211/3197cb94-7317-495a-a867-39be7572593c)

The first window, labeled "Manage accessories", allows you to easily enable or disable additional accessories for your cahracter. For example, if your character has a hat or a tail, just select the appropriate item from the list and press the "Enable" button. This will cause the bones used to animate a given accessory to appear in the 3D view. You can also disable each accessory at any time by selecting it from the list and pressing the "Disable" button. A white dot next to the name indicates whether the accessory is currently turned on or off.

![obraz](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/79153211/cef9e068-1684-4d93-8ac9-d0c757575812)

Next are „Limb settings”. They allow you to adjust the settings of the basic rig to the needs of your character. Currently available settings are:
* **Fingers** - allows you to set the number of fingers on your character's hands, from 0 to 5.
* **Arms** - if your character doesn’t have hands directly connected to the body, e.g. only hands levitating in the air, select the "Hands only" setting to turn off unnecessary bones.
* **Legs** - similarly to hands, by selecting the "Feet only" option you can set your character's legs in such a way that the feet are not directly connected to the body. You can also turn off the legs completely.
* **Head** - same as previous ones, the "Neck disabled" option allows you to set the head to the levitating limb mode.

![obraz](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/79153211/4ca46482-c28a-4240-9488-f1369335061b)

If you have enabled your character's hair in the accessories window, you will see additional „Hair settings”. These settings will help you quickly adjust your hair bones settings to match your character's hairstyle. There are 3 different categories available:
* **Bangs** - for bangs settings
* **Sides** - allow you to turn the hair on the sides of your character's head on or off
* **Back** - there are presets for long hair, ponytails and twintails to choose from. You can also turn them off completely.

After selecting the settings that suit you, use the "Apply" button to confirm them. This will cause the rig visible in the 3D view to update to the selected settings.

------------
### 5. Hands and fingers

When you start editing the hand, you will notice that it is made up of many different bones. For clarity, below I will describe how to use them correctly and what exactly they are used for.

![obraz](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/79153211/ea4fb052-7417-429c-bc80-495abeb8b130)

Hand - this bone is the most important here. Even if the hand has 0 fingers, this bone is always present. Its beginning should be in the middle of the wrist. It should end where your fingers begin, but it doesn't have to. It is important that it is positioned approximately in the middle of the hand.

![obraz](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/79153211/901112de-ed97-469f-9c26-b74006e409e0)

Each finger (except the thumb) begins with a large bone in the middle of the hand marked number 1. The arrangement of these bones defines the size of the hand and helps in the correct deformation of the hand as a whole. Like the "Hand" bone, they should be located inside the hand.

![obraz](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/79153211/ab8cae78-af7d-4d14-8dec-59675143328a)

The remaining bones numbered 2 to 4, are the actual fingers. Each of these bones corresponds to one segment of the finger, so the end of each of them will be the bend of your character's finger. Remember that the orientation of the bones matters. If you set the transformation mode to "Normal", you will see that the back of the finger is marked with the Z axis (blue one) pointing upwards. If this is not the case for you, you can easily rotate the selected bones using the ctrl+R shortcut.

![obraz](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/79153211/c5dd8eed-aabe-45f4-857b-ce4f0c37cc3b)

------------
### 6. Legs and feet

While the thighs and shins are quite obvious, the feet can be problematic. Therefore, below is a brief explanation of how the foot bones should be positioned.

![obraz](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/79153211/62ddd9d9-d44c-4c30-8ac5-dc92e908015f)

The foot consists of 2 bones: "Foot" and "Toe". There is currently no bone responsible for the heel. The "Foot" bone connects directly to the "Shin" bone and serves a similar function to the "Hand" bone for arms. Its beginning should be at the point where the character's ankle is. This is the point from which the entire foot will rotate. The second bone, the "Toe", is the character's toes and is not that important. It should start at the beginning of the foot, but does not have to end where the toes should begin. Depending on its size, the toe animation will be more or less visible. It's up to you.

------------
### 7. Symmetrize Tool

By default, the "X-Axis Mirror" option is enabled in the tool, which allows you to edit both sides of the character at the same time. If you don't want to use it, you can turn it off at any time. It is located in the upper right part of the 3D view.
You can also set the symmetry manually. Just select any part of your character, e.g. the left arm, press „W” and then select the "Symmetrize" option. This will make the opposite side of the skeleton (in this case the right arm) line up symmetrically to the bones you have selected.

![obraz](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/79153211/326add7e-c7f5-4e1e-b2f6-eb0104d49f29)

------------
### 8. Generate Rig

![obraz](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/79153211/16301145-d626-4f90-b471-7eb62677b7ae)

Once satisfied with the setup, click the "Generate Rig" button. Depending on the settings, generating the rig may take up to several seconds.

![obraz](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/79153211/5877914f-210f-4cf6-a093-9c2bcd2dd2c8)

If everything has been done correctly, you will receive a small message confirming that the rig has been generated successfully.

------------
### 9. View Rig

Choose the Original Armature, select the character pose option on the left, and then select 'Rest Position' to view your rig aligned with your character.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/435f11de-2318-4ce0-b0ff-b91800864d44)