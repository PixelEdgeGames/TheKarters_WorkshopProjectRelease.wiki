# Custom Characters - Face Animations
---

This step is optional but enhances the character's overall appearance, as the face will animate during all animations. It's quite simple, so we recommend creating some face animation poses.

Face animations employ a technique known as shape keys. This means that for each predefined pose like Smile, Closed Eyes, Kiss, we don't use bones but rather modify the face mesh directly to achieve the desired outcome (for a Smile, the lips' vertices need editing).

These are the Face Poses we need to define & Shape:
| Eye Actions         | Mouth Actions | Eyebrow & Eye Directions |
|---------------------|---------------|--------------------------|
| CloseEye L          | JawDown       | Eyebrow DOWN L           |
| HalfCloseEye L      | Smile L       | Eyebrow DOWN R           |
| CloseEye R          | Smile R       | Eyes LEFT                |
| HalfCloseEye R      | Kiss L        | Eyes RIGHT               |
|                     | Kiss R        | Eyes UP                  |
|                     |               | Eyes DOWN                |

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/74d0a706-05ba-47ec-a516-f612f68f2907)

# Shape Keys - Initialization
---

Select your character model and switch to 'Object Data Properties' mode.
Add the initial shape key by clicking + : This is termed 'Basis'. It serves as the base shape key from which we can generate new shape keys for each face pose of the character.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/db96fddb-7099-4579-b923-6df32b82c428)

# Shape Keys - Face Pose Creation
---

To create a new Shape Key, click + and name it appropriately. In the following example, we create the shape key 'Smile':

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/c2f8e185-eaf5-4029-b123-db157a2bf35c)

Switch to Sculpt Mode:

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/7feca4d7-c161-44e9-8559-d44393bf9b8a)

Set your shape key strength to 1.0 (to edit this specific shape key):

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/99c1ab21-a23c-4560-b489-dcd1153225f3)

Now, begin molding the face to the desired shape. 

In the top right corner, you can adjust the brush size and strength, and by holding Right Mouse Down, you will alter the range toward the target direction:

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/e6bb5509-a718-4243-ac01-d4934597db8f)
![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/573599b9-376c-44ed-b6f6-8731b0ba66c6)

Perform this step for each required shape key.

**!! Ensure only one shape key weight is set to 1 so you will only edit one shape key at a time.**

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/28eec823-cd67-4006-b4f7-df027211570e)

# Shape Keys - Copying all Face Shape Keys from another Skin
---

If you've created face shape keys for the same character (with an identical face) but a different outfit, there's no need to recreate shape keys - you can copy them from the source object.

Choose File->Import and import the character from which you want to copy shape keys (the character will be deleted afterward).

Drag the source model to 'Source' and the target model to 'Target', then click the Copy Shape Keys button.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/824e7854-f3f7-46ea-b5a4-b7344b769436)

Afterwards, the copied shape keys should appear in your character. You can now delete the source character.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/778b3cc1-d228-482e-9d29-0aed6e70d67c)

After copying shape keys to our character, we still need to assign drivers to each shape key - see the step below.

# Shape Keys - Copying Drivers to newly created shape keys
---

This final step enables face poses in character animations. We need to copy Drivers from the source shape keys to the newly created ones.
Switch back to 'Object Mode':

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/2ade8608-9a5f-46a3-b753-c5bb947407e7)

Select the Example Character and use the Right Mouse Button on the corresponding shape key value (for example, Smile). A new menu should appear with an option 'Copy Driver' - select it. (If 'Copy Driver' doesn't appear, ensure you clicked on a value colored purple).

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/27c1de53-cf5d-4ae3-a276-4f05ff9d284f)

Now copy this driver to our shape key. Select our character and paste this driver into the corresponding shape key value. After pasting, our shape key should turn purple. (Right-click on VALUE to see an option to copy/paste Driver).

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/c9e8130f-c173-4c60-bf96-868c128728ef)

Repeat this process for each shape key. If you wish to edit a shape key and change its value after assigning the driver, first right-click on the value and choose 'Remove Driver'.

# Face Animation Verification
---

Click Trick animation preview to verify if the character's face animates (the mouth should open).

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/765b10c5-64b9-4be0-9140-9a8c494f8699)

---
And that's all - the face animations are ready and will automatically be used in character animations :)
