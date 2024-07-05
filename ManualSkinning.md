# Manual Weights Editing - ADVANCED
-----------------

# Gradient method

If a part of the mesh is stretched or if some part of the mesh appears to be incorrectly attached to a bone, manual editing is required to make the necessary improvements. This is an advanced technique. If you are not satisfied with your edits, you can always revert to auto mesh skinning.

Select Rest Pose - Standing, so we can easily identify the target bone and the part of the mesh that requires improvement.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/931d336b-b4ba-423d-949d-9a590368bf4f)

Select the model and press the "Toggle Manual Mode" button.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/04592f9a-4933-4f85-8a7d-c233bedb08e1)

You should enter Weight Painting Mode.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/a8d7686c-b0b0-4575-ba08-70e2bbce3ead)

1. Select Bone - Ctrl + Left Click.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/e256c9ef-fbe2-47e4-b263-e516f0453cee)

2. Enable Paint Mask. This will allow you to select only the model parts you want to edit.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/ad9a8110-4cd2-459b-9134-08abff263bcd)
![obraz](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/79153211/90d9b0d9-b48d-4f41-a8bc-e4e9b76e346e)

Double press 'A' to clear the current selection.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/55970ee0-0b83-473f-abc0-dbf6c7e0a3c7)

3. Select Mesh - Hover the mouse over the target mesh and click 'L'.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/a63abf75-0de9-498d-95bf-e9e9ee586617)

4. Choose Mode (Draw to affect mesh, Subtract to remove mesh being affected by bone).

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/68bc6638-87b4-41a6-8f6f-5771991cb39a)

5. Fill the mesh with gradient color - Hover the mouse over the mesh, press ALT, and press and hold the left mouse button to assign a gradient. Move the mouse left-right/up-down to fill the mesh with color or to remove color with subtract mode.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/ed01c8ba-b5c9-4b40-9ec4-803c8cdeddbd)

6. Finish editing the bone by deselecting edit mesh. Repeat the process for other required bones.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/cb6a6f2f-7281-435f-86d5-4b18898d72f7)

# Brush method

If you want or prefer to work this way, or your character is not divided into easily accessible, geometrically separate elements, you can also use the standard method of painting weights. This method, unlike the previous one, requires more work, but is also more universal.

1. To enter Weight Paint mode, select your model and press the "Manual Mode" button. You can find it in the "Skinning Tools" panel.

![obraz](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/79153211/ae25df9b-90ae-46c9-b228-27897b55a7e0)

2. Select the bone whose weight you want to modify.

![obraz](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/79153211/1b0731fc-7207-487b-9536-56aec4bdd045)

3. Select the brush you want to use to edit your bone's weights. "Draw" or "Add" to increase the influence of a given bone, or "Subtract" to decrease it. You can find this panel in the upper left corner of the 3D Viewport.

![obraz](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/79153211/09af0c95-531d-4e95-b2b9-21bacb4dabd9)

4. Now you can start painting weights freely on your model.

![obraz](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/79153211/82bb1f55-315e-4847-a066-9d609b8720f3)

If you want, in the upper right corner of the screen you can turn on symmetry on the X axis to paint both sides of the model at the same time.

![obraz](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/79153211/b55e7889-4591-4ebc-830e-edf8942c2e29)

5. You can quickly preview how your model is deforming by pressing the "Pose" button. This way you can easily see what the currently edited character element looks like in different poses.

![obraz](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/79153211/81c04e36-b75c-4d08-b12d-00c99e33321d)

![obraz](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/79153211/a220cb47-3a62-4246-99c7-5edaff7b4546)
