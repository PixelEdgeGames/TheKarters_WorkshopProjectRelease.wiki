# Custom Characters - Rigging
-----------------
Each character possesses unique proportions and sizes. 
Using this tool, you will align the default game skeleton with your custom characters by positioning the bones for the head, body, arms, and legs correctly.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/32354e16-6324-4f19-a802-317b7788a2f9)

------------
1. In the Scene Collection view at the top right, select 'Armature'. **(This step is mandatory before clicking the EDIT RIG button!)**

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/bbf1693d-dca5-436c-b907-35bb1e0ecbb3)

------------
2. To enter the Rig Menu, click the 'EDIT RIG' button.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/be0dd85a-68f2-41be-9729-a68ff20280a1)

------------
3. Hide the Example Kart and Character.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/82ef3908-399f-4bc6-b193-86dcd1451433)

------------
4. Navigation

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

4. To select bones, use the Left Mouse Click. 
5. To select multiple bones, hold Shift and Click, or press and hold the Left Mouse button.
5. For marking multiple bones, use the C shortcut.
   1. Press C to activate the selection tool.
   2. Press and hold the Left Mouse button to select multiple bones.
   3. Press ENTER to confirm the selection.
   4. Rotate the camera to ensure all desired bones are selected (it's easy to miss some hand fingers). Press C to restart the selection process if necessary.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/a360af57-16b6-4046-bdc2-f64aaae2fb8e)

------------
5. Transforming Bones

Switch to World Space for easier bone positioning, as this will move them relative to world space rather than a specific bone. Set to Bounding Box and Global Space.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/3c4e9fbe-0a89-439d-85e8-c5bd20b45dd4)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/f8aee7f6-324a-473e-a53c-2ebe85ef0bca)

To move bones, press and hold the small white circle.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/8af58595-3f8b-43ec-812a-7722b735ab62)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/78ecd238-a445-4ea4-9b63-3ab6f7238441)

------------
6. Main Hand Bone

Each hand has a Main Hand Bone (visible on the screen) - position this bone to cover the entire hand (the first sphere at the start of the hand and the second sphere at the end, just before the fingers).

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/569d050d-fd70-45c8-bf41-8804af8e6177)

------------
7. Hand Fingers

Adjust the bones to fit your model. If your model has fewer than five fingers, select a set of finger bones and move them outside the model to indicate they are not to be used. Below, one finger is aligned (three more to set), and one finger is positioned below the hand to indicate it will not be used.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/2b4a948e-5197-4ba6-b9bf-8694d1a54e30)

------------
8. Extra Rig Bones

The rig includes extra bones for animating custom elements such as:
* Hat
* Backpack
* Long Hair
* Tail
Align these on your character if you intend to use them. Below, we adjust the backpack bone pivot slightly higher and ensure the bone's length is correct.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/d735152c-97b1-44f4-bdf9-9bf3c3e76f62)

------------
9. Symmetrize Tool

Blender features a symmetrize function that allows for the alignment of one side of the character (such as the right arm) and then mirrors the bones to the opposite side. This tool is beneficial for setting up arms and legs.

Select the arm to mirror, right-click, and choose 'Symmetrize'.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/67377c7f-b494-432e-8d95-76568ac24c5b)

------------
10. Disabling Bones

For optimal results, deactivate bones that are not used (Hat/Hair/Backpack/Tail/Finger). To do this, select each bone, navigate to Bone Properties, and uncheck the 'Deform' option. Below, we disable the Hat bone as it is not in use.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/922329cd-1c87-451f-bbeb-cfcdeffc8bb2)

------------
11. Generate Rig

Once satisfied with the setup, click the Generate Rig Button.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/1f1f91a0-0bec-4dfd-afe9-51a7b64e9bdb)

------------
12. View Rig

Choose the Original Armature, select the character pose option on the left, and then select 'Rest Position' to view your rig aligned with your character.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/435f11de-2318-4ce0-b0ff-b91800864d44)
