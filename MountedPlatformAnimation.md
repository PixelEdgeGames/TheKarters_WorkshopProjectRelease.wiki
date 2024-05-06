# Introudction

In the game half of the items are hold in character hand like Bazooka,Machinegun, Shortgun etc. where other half of the items are mounted on the back of the vehicle. That's why when player got the item like Booster, Shield etc. back of the vehicle is transformed into platform where this item is mounted.

There are 2 ways of possible animation types:
1. Back of the vehicle / Engine is rotated. After rotation item is placed on flat surface.
2. Back of the vehicle vertices are transformed-flattened to create flat surface where the items are going to be mounted.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/27561f08-6f5c-4008-83af-c3ca98674cbc)

In reference model you can see the reference platform. We need to ensure that our vehicle transformation will make flat surface exactly in this spot at this height.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/2b37b715-6117-40db-9e70-d02bd0bdde25)

# Engine Rotation

First way to transform the back of the vehicle is to rotate the engine in a way that flipped model will form the flat platform.
This solution will give the best feel because it will look like the vehicle has mechanism for transforming back into mounting platform. Unfortunately not every vehicle can support that and in that case please use 2nd solution.

WIP - add info how to support engine rotation

# Engine ShapeKey Transformation

Simillary to creating character face we can create transform animation using shape keys. This solution will allow us to flatten and transform vertices for the back of the vehicle, making it pretty easy to create flat platform at the back.

## Adding Shape Keys
Select your vehicle mesh and click on 'Object Data Properties' to see a window to add shape keys. Double click on '+' to add Base and Key1 shape keys. 

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/d536fc16-b679-4d0f-b9e1-ee49be9445bf)

Rename (double click on name) 'Key 1' into 'BackTransform' . Leave the 'Base' name as it is.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/85a1faf5-aee2-45da-91f4-42689f3c6dff)

Set BackTransform shapekey Value to 1

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/b03f5e70-2600-4a4f-9e78-ec62978d88f1)

## Transforming BackEngine Vertices

Now we need to transform vertices in a way to create flat surface like in the reference model paltform. We can transform vertices by selecting our mesh and choosing Edit Mode (will allow us to move, rotate and scale selected part of the mesh) or Sculpt Mode (will allow us to form the back of the model like using brush tools)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/2f5ce4f2-bc45-4ad3-8524-79dbbc075aa2)

Ensure shape key value is set to 1

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/b03f5e70-2600-4a4f-9e78-ec62978d88f1)

Lets enable reference model if it was hidden. This will show us the reference paltform that we need to align to

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/f06c4e56-1121-44db-bfbb-2cd3d0f9e3e9)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/52fcfb9a-35f4-41a8-8684-e01b75fd4106)

### Transforming vertices using Edit Mode

Hover the mouse on target mesh and press L to select all parts that you want to edit

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/5ee31ba0-d82a-4ec6-9c1e-291031427911)

We can scale the whole engine to make it flat. To do that change Space to Local Space

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/27b36ddf-f124-4fb1-9c08-d5cea1844bac)

Now we can rotate camera and scale it using this gizmo.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/d396b1e3-9c71-4203-b0e4-350dd68b7fd1)

You can also select only part of the engine by hovering mouse on it and pressing L key. You can move this part, rotate or scale to make back of the vehicle look nice in this state.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/a0e348c1-0a96-4903-9dbf-9995e0fc3178)

### Sculpt Mode - advanced, not suggested

You can transform the back of the vehicle by scaling, rotating and moving parts of the mesh using Edit Mode, but you can also sculpt the mesh using sculpt tools.
Scultpting is more advanced and require better understanding of scultping meshes in blender. If you want to experiment with this method you can select sculpt Mode and Brush. Then you can sculpt by pressing left mouse click or shift+left mouse click to erase mesh.


![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/454f34fa-a913-43dd-8710-b88857f316f0)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/e27fce83-dfca-401c-8510-0e3b8a3b6074)


### Preview

When you are happy with the results you can deselect and select vehicle again to have an option to change smoothly the shape key value and see how the transformation will look (you can hover the mouse over value press,hold and move mouse to change value)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/783a0f27-ab30-4496-ad66-3cdbc78d0868)

And that's all - select 'Object Mode' to go back

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/d635112f-56f7-4be7-8796-c684ec8c048e)

## Final - Copy Driver to shape key

Now we need to copy Driver into our shape key. Please select Reference/PreviewKartModel and right click on Purple Shape Key .

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/5acc5694-86a3-4d38-84eb-d62703584d4e)

Press Copy Driver 

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/10fdd6b0-c8d1-4c1c-875a-a9114e033623)

Select your vehicle again and right click on shape key that you just created (gray color). 

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/1211f571-e50f-420d-a59c-198fc9402819)

Then select 'Paste Driver'. 
![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/a338fa40-aa04-446a-a873-6343161794ce)

Your shape key should turn purple as well

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/b7e7a122-0f11-4fc0-a617-c6e470603749)

That's all. Now we can move to the last step - removing not used wheels and suspension meshes and actually exporting our vehicle with all animations!
