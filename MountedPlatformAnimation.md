# Introduction

In the game, players hold some items in their character's hand, such as the Bazooka, Machinegun, Shotgun, etc., while others are mounted on the back of the vehicle. Consequently, when a player acquires items like a Booster or Shield, the back of the vehicle transforms into a platform where the item is mounted.

There are two possible animation types:

1. **Engine Rotation:** The first method involves rotating the engine so that the flipped model forms a flat platform. This solution provides the best feel because it gives the impression that the vehicle has a mechanism for transforming into a mounting platform. Unfortunately, not every vehicle can support this method. In such cases, please resort to the second solution.

2. **Engine ShapeKey Transformation:** Similar to creating a character's face, we can create a transformation animation using shape keys. This method allows us to flatten and transform vertices for the back of the vehicle, making it relatively easy to create a flat platform at the back.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/27561f08-6f5c-4008-83af-c3ca98674cbc)

In the reference model, you can see the reference platform. We need to ensure that our vehicle transformation will create a flat surface exactly at this spot and at this height.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/2b37b715-6117-40db-9e70-d02bd0bdde25)

***

# Automatic Method

If you are not very familiar with Blender, or simply don't want to spend the extra time creating Back Platform animations, there is an automatic solution available in the Kart Tool.
Depending on which back platform transformation mode you selected in the Rig Editing step, the automatic method will produce a different result. Currently, there are 2 modes available.

![obraz](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/79153211/42625141-e626-431f-b98e-8efa0497fc32)

In both cases, however, using the automatic tool looks the same.

### Marking the Back Platform

The first step is to mark which part of your model is going to be transformed into an item platform. To do this, select your model and go to manual skinning mode.

![obraz](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/79153211/c4eaf18e-d3ee-4d73-af13-d18cabd0024f)

From the list of available bones, select "BackPlatform", then select the appropriate part of your model.

![obraz](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/79153211/c50c23a8-3730-437d-9251-8293c3625147)
![obraz](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/79153211/8ebe89f5-6d85-49c5-b871-a032b1877d22)

In this example the entire engine and spoiler are selected. These elements will later be transformed into an item platform.

![obraz](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/79153211/15eae075-f186-4885-b24a-8cc8897e2b39)

Once you're satisfied with your selection, select "Apply" from the right panel. Make sure the bone selected from the list is "BackPlatform".
If you see your selection highlighted in red, everything was done correctly. Now you can exit skinning mode.

Now, select your model again and from the right panel select `Auto Back Transform`.

![obraz](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/79153211/af814678-b0ff-41e7-879d-935bca944e7c)

If everything was done correctly, you will see following message.

![obraz](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/79153211/56c91051-5921-4a4a-bea6-2a84fdb396ca)

Congratulations, you have successfully generated a transforming item platform for your kart!

If you want to see what your platform will look like, you can do so by going to the "Animation" tab at the top of the screen.

![obraz](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/79153211/30bfdbec-2b34-43e0-87ca-bc8b557051b0)

Select your Armature, then choose the "back_transform_ON" animation from the list at the bottom.

![obraz](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/79153211/95a4d5e1-4d17-44b2-93b3-b8fca67df5ee)

Now you can preview your animation to check if the automatic effect looks good enough for you. If you want, you can enable `ReferenceModel` in the outliner and see that the automatically generated transformation flattens the selected element of your kart exactly to the level defined by the `ReferenceModel`.

![obraz](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/79153211/96f6c6e0-ad51-4849-9bbe-89a5b743939b)


# Engine Rotation

The first method to transform the back of the vehicle involves rotating the engine so that the flipped model forms a flat platform. This solution provides the best feel because it gives the impression that the vehicle has a mechanism for transforming into a mounting platform. Unfortunately, not every vehicle can support this method. In such cases, please resort to the second solution.

However, if your kart meets the appropriate requirements, you can try preparing a rotation-based platform animation for it. The whole process is very simple and actually consists of only 2 stages.

## Setting up Rotation bone in Edit Rig mode

The first thing you need to do is set the `BackPlatform` bone (it has the shape of two arrows) in such a place that after rotating it, your platform will be in the right place. If you don't know where your pivot point should be, don't worry - you can always go back to Edit Rig mode and correct the position of this bone until you achieve good result.

![obraz](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/79153211/259fe7e9-5792-4db7-8006-714e082ccfcc)

When the bone responsible for rotation is in the right place, it's time to mark the appropriate part of the model in the manual weight painting mode. With your model selected, go to `Manueal Skin` mode from the panel on the right.

![obraz](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/79153211/59536ccf-c3ee-4555-953f-f27959f31bb5)

Just like when creating an automatic deformation, select the appropriate part of your model and then select the BackPlatform bone from the list. Then press the Apply button to mark your selection as the back item platform.

![obraz](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/79153211/7d224ef2-a20b-45c8-8b99-46e3754bbe34)

After this step, your platform will now be animated and should rotate in the appropriate animations. If you want to make sure your rotation point has been placed in the correct location, you can check this by enabling a `ReferenceModel` in the outliner. After transformation, your platform should approximately match the platform level of the example model.

![obraz](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/79153211/ce588cd5-132b-4556-9467-25f3dcb90d85)

If you find it difficult to find the right rotation point, you can try using an automatic tool. `AutoBackTransform` will set the appropriate rotation point for you, as long as your platform has a flat enough surface.

![obraz](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/79153211/56f76ad9-0fc0-4f74-888f-cfd5c246fabc)

# Engine ShapeKey Transformation

Similar to creating a character's face, we can create a transformation animation using shape keys. This method allows us to flatten and transform vertices for the back of the vehicle, making it relatively easy to create a flat platform at the back.

## Adding Shape Keys

To add shape keys, select your vehicle mesh and click on 'Object Data Properties'. Double click on '+' to add Base and Key1 shape keys.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/d536fc16-b679-4d0f-b9e1-ee49be9445bf)

Rename (double click on the name) 'Key 1' to 'BackTransform'. Leave the 'Base' name as it is.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/85a1faf5-aee2-45da-91f4-42689f3c6dff)

Set the BackTransform shapekey Value to 1.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/b03f5e70-2600-4a4f-9e78-ec62978d88f1)

## Transforming BackEngine Vertices

Now, we need to transform vertices to create a flat surface similar to the reference model platform. We can transform vertices by selecting our mesh and choosing Edit Mode (which allows us to move, rotate, and scale selected parts of the mesh) or Sculpt Mode (which allows us to shape the back of the model using brush tools).

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/2f5ce4f2-bc45-4ad3-8524-79dbbc075aa2)

Ensure the shape key value is set to 1.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/b03f5e70-2600-4a4f-9e78-ec62978d88f1)

Let's enable the reference model if it was hidden. This will display the reference platform that we need to align with.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/f06c4e56-1121-44db-bfbb-2cd3d0f9e3e9)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/52fcfb9a-35f4-41a8-8684-e01b75fd4106)

### Transforming Vertices using Edit Mode

Hover the mouse over the target mesh and press L to select all parts that you want to edit.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/5ee31ba0-d82a-4ec6-9c1e-291031427911)

We can scale the whole engine to make it flat. To do that, change the Space to Local Space.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/27b36ddf-f124-4fb1-9c08-d5cea1844bac)

Now we can rotate the camera and scale it using this gizmo.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/d396b1e3-9c71-4203-b0e4-350dd68b7fd1)

You can also select only part of the engine by hovering the mouse over it and pressing the L key. You can move, rotate, or scale this part to make the back of the vehicle look nice in this state.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/a0e348c1-0a96-4903-9dbf-9995e0fc3178)

### Sculpt Mode - Advanced (not suggested)

You can transform the back of the vehicle by scaling, rotating, and moving parts of the mesh using Edit Mode, but you can also sculpt the mesh using sculpt tools.
Sculpting is more advanced and requires a better understanding of sculpting meshes in Blender. If you want to experiment with this method, you can select Sculpt Mode and Brush. Then you can sculpt by pressing the left mouse click or shift+left mouse click to erase mesh.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/454f34fa-a913-43dd-8710-b88857f316f0)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/e27fce83-dfca-401c-8510-0e3b8a3b6074)

### Preview

When you are satisfied with the results, you can deselect and select the vehicle again to smoothly change the shape key value and see how the transformation will look (you can hover the mouse over the value, press, hold, and move the mouse to change the value).

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/783a0f27-ab30-4496-ad66-3cdbc78d0868)

And that's all - select 'Object Mode' to go back.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/d635112f-56f7-4be7-8796-c684ec8c048e)

## Final - Copy Driver to Shape Key

Now we need to copy Driver into our shape key. Please select Reference/PreviewKartModel and right-click on the Purple Shape Key.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/5acc5694-86a3-4d38-84eb-d62703584d4e)

Press Copy Driver.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/10fdd6b0-c8d1-4c1c-875a-a9114e033623)

Select your vehicle again and right-click on the shape key VALUE that you just created (gray color).

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/1211f571-e50f-420d-a59c-198fc9402819)

Then select 'Paste Driver'. (right click on Value to see an option to paste driver)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/a338fa40-aa04-446a-a873-6343161794ce)

Your shape key should turn purple as well.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/b7e7a122-0f11-4fc0-a617-c6e470603749)

That's all. Now we can move to the last step - removing unused wheels and suspension meshes and actually exporting our vehicle with all animations!

***
