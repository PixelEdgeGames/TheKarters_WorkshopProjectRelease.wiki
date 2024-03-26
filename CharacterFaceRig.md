# Custom Characters - Face Animations
-----------------

This step is optional but will improve the overall feel of the character, because during all animations the face will be animated as well. It is very easy to do so we encourage you to create at least some face animation poses.

Face animations use the technique called shape keys - what does it mean is that for each predefined pose like Smile, Closed Eyes, Kiss we are not using bones but directly editing the face mesh to get the desired result (for Smile we need to edit lips vertices). 

These are the Face Poses that we will need to define & Shape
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
-----------------

Select your character model and choose 'Object Data Properties' mode.
Add initial shape key using + : It is called 'Basis' This is the shape key base and from now on we can create new shape keys for each of the character face pose.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/db96fddb-7099-4579-b923-6df32b82c428)

# Shape Keys - Face Pose Creation
-----------------

Click + to create new Shape Key and name it accourdingly. In the example below we will create shape key 'Smile'

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/c2f8e185-eaf5-4029-b123-db157a2bf35c)

Choose Sculpt Mode

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/7feca4d7-c161-44e9-8559-d44393bf9b8a)

And set your shape key strength to 1.0 (this way we will edit this shape key)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/99c1ab21-a23c-4560-b489-dcd1153225f3)

Now you can start shaping face to target shape. 

On top right corner you can change brush size and strength and by Right Mouse Down you will transform range toward target direction

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/e6bb5509-a718-4243-ac01-d4934597db8f)
![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/573599b9-376c-44ed-b6f6-8731b0ba66c6)

Perform this step for each of the required shape key.

**!! Ensure only one shape key weight is set to 1 so you will only edit one shape key at the time.**

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/28eec823-cd67-4006-b4f7-df027211570e)

# Shape Keys - Copying all Face Shape Keys from other Skin
-----------------
If you created face shape keys for the same character (with exactly the same face) but different outfit - then you don't need to create shape keys again - you can copy them from source object.

Chose File->Import and import character that you want to copy shape keys from (we will delete it afterwards)

Drag source model to 'Source' and Target model to 'Target' and choose Copy Shape Keys button

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/824e7854-f3f7-46ea-b5a4-b7344b769436)

Afterwards you should see copyied shape keys into your character. You can delete the source character now.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/778b3cc1-d228-482e-9d29-0aed6e70d67c)

After copying shape keys to our character we still need to assign drivers to each of the shape key - see the step below.

# Shape Keys - Copying Drivers to newly created shape keys
-----------------

This is the last step to support face poses in character animations. We need to copy Drivers from source shape keys into newly created ones.
Lets switch back to 'Object Mode'

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/2ade8608-9a5f-46a3-b753-c5bb947407e7)

Select Example Character and use Right Mouse Button on corresponding shape key value (for example Smile) - new menu should appear with an option 'Copy Driver' - lets choose that. (If you don't see Copy Driver option, please ensure you clicked on Value that is colored in purple)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/27c1de53-cf5d-4ae3-a276-4f05ff9d284f)

Now we will copy this driver into our shape key. Select our character and paste this driver into corresponding shape key value. After pasting this value, our shape key should turn purple. (Right click on VALUE to see an option to copy/paste Driver)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/c9e8130f-c173-4c60-bf96-868c128728ef)

Repeat this process for each shape key. If you want to edit shape key and change its value after assigning driver you need first to right click on the value and chose 'Remove Driver'.

# Face Animation verify
-----------------
Click Trick animation preview to see if the character face is animated (mouth should be open )

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/765b10c5-64b9-4be0-9140-9a8c494f8699)

-----------------
# And that's all - face animations are ready and they will be used in character animation automatically :)
