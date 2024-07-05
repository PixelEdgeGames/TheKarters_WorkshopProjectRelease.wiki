# Custom Characters - Face Animations
---

This step is optional but enhances the character's overall appearance, as the face will animate during all animations. It's quite simple, so we recommend creating some face animation poses.

Face animations employ a technique known as shape keys. This means that for each predefined pose like Smile, Closed Eyes, Kiss, we don't use bones but rather modify the face mesh directly to achieve the desired outcome (for a Smile, the lips' vertices need editing).

These are the Face Poses we need to define & Shape:
| Eye Actions         | Mouth Actions | Eyebrow & Eye Directions |
|---------------------|---------------|--------------------------|
| CloseEye L          | OpenMouth     | Eyebrow DOWN L           |
| HalfCloseEye L      | Smile         | Eyebrow DOWN R           |
| CloseEye R          | Kiss          | Eyes LEFT                |
| HalfCloseEye R      |               | Eyes RIGHT               |
|                     |               | Eyes UP                  |
|                     |               | Eyes DOWN                |

![obraz](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/79153211/1418aed5-596e-45c6-85a4-07a6346bcf0f)

You don't have to create all the Shape Keys if you don't want to. You can create only selected ones, but remember that the animations will only contain as many facial expressions as you prepare. To help you decide whether and how many facial expressions you want to create for your character, below is a short description for each of them.

* **CloseEye** - split into 2 sides, this Shape Key defines what each of your character's eyes look like when the eyelids are fully closed.
* **HalfCloseEye** - (Optional) - due to how Shape Keys work from a technical point of view, sometimes it may happen that your character's eye only looks correct in 2 states - when it is fully open and fully closed. You can check this by setting the CloseEye Shape Key value to 0.5. If you notice that your character's eyelids don't look correct in this setting, you can use this Shape Key to fix this issue.
* **OpenMouth** - when set to 1.0, your character's mouth should be fully open. It is important that the open mouth looks as neutral as possible. Any additional emotions will be mixed with this Shape Key later.
* **Smile** - one of the shape keys that needs to be checked and matched to 2 cases. The first is when it works on its own - your character's mouth should look smiling. Second, when your character's mouth is open - the Smile Shape Key should look natural in this case as well. So when creating your smile, make sure it looks good in both cases.
* **Kiss** - just like the Smile, Kiss is also mixed with the OpenMouth Shape Key in some animations. when creating it, make sure it looks good both on its own and with an open mouth. In the latter case, your character's facial expression should resemble surprise or the pronunciation of the letter "O".
* **Eyebrow DOWN** - for simplicity, eyebrow deformations are limited to only one Shape Key. In this case, lowered eyebrows should resemble irritation if the eyes are open, and boredom if the eyes are at least half closed.
* **Eyes LEFT/RIGHT/UP/DOWN** - in most cases, the eyeballs are rigged with bones, but in this case the universality of the rig was more important, which is why these deformations are also defined using Shape Keys. Also for the sake of simplicity, these deformations are not divided into left and right sides. Each of these 4 Shape Keys is responsible for the direction in which the character's eyes are looking.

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
![obraz](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/79153211/e4ca2960-9e59-4326-8c97-6fd82338046a)

Perform this step for each required shape key.

**!! Ensure only one shape key weight is set to 1 so you will only edit one shape key at a time.**

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/28eec823-cd67-4006-b4f7-df027211570e)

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
