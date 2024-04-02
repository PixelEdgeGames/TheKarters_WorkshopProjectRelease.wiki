# Navigation Points - Main Road
------------------

This step is a crucial part before setting up final gameplay elements like item boxes, road blockers, and minimap.

In this step, we will place navigation points across the entire track. Please ensure your track layout is nearly finalized, as any changes will necessitate updating these points to match the track.

These navigation points are essential for AI paths and the race position calculation algorithm. They also guide the placement of item boxes on the race track at correct distances from the finish line.

First, select or create a new Road Point Tool.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/3c043c7a-3c77-4f05-b564-dd10e73f041a)

Change the scene rendering type to 'Shaded Wireframe'; this will aid in placing points in optimal locations. You can revert to Shaded view after setting up the points. This view will overlay your mesh triangles on top of the models.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/41fa21c8-5302-4ddf-84b8-37c8c793a2fb)

Press 'Create/Edit Source Points' to start creating points. During this phase, selection of other objects is disabled.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/3664277d-4952-4bc3-80f2-5d898887ca60)

Hold the Right Mouse Button to navigate the camera. Use the Left Mouse Click to perform a raycast on the collider and create a point at the raycast location. Successful raycast requires a mesh with a MeshCollider/Collider.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/37705b0e-3f8f-420c-a25b-7317eb208dd1)

Continue creating points starting from just after the finish line or start positions, and proceed along the Main Road up to just before the finish line. Creating a loop with the points is recommended for looped tracks.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/adfd1a82-65cb-443f-9791-14de657dd06c)

You can stop creating points to adjust their locations, add new ones with ctrl+d, or delete existing ones manually from the Hierarchy. Resume placing points by pressing 'Create/Edit Source Points' again.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/4c172a16-da7f-4c5a-9113-66dffc40d594)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/3d59b5f9-ea6e-4558-b360-971dbe706507)

Always aim to place points in the middle of the drivable path. If an obstacle divides the road into two possible paths, choose one side. These points will guide AI, ensuring they can navigate the track without issues.

In the example below, we placed points in the middle of the road. However, near the ramp, we chose to position points in the middle part of the road next to the ramp. This approach directs AI to avoid the ramp or obstacle.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/f7cd7f73-455f-425c-854c-a94948f7caca)

Initially, place points only on the Main Road. We will address alternative routes later.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/98f2f76a-bcd7-4d6a-8879-544ebeed88f3)
![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/7fc12a27-0cbf-43ae-ac10-b14fff2b5539)

For a looped Main Road, start just after the finish line and continue making points up to just before the finish line.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/58ca4be9-495e-41a7-bfee-8e1ec6b6423a)

Upon completing the Main Road, click the stop editing button and rename the RoadPointTool to 'RoadPointTool - Main Road' or another name indicating it's for the main road.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/1f5e1358-b617-42a2-b124-6a9b05dfc86e)

# Navigation Points - Alternative Roads
------------------

Alternative roads offer different paths or shortcuts. These paths can be blocked by obstacles and create alternative routes for AI. Create points for alternative roads that extend more than a few meters.

A side road parallel to the main road is considered an alternative road. If a central obstacle splits the road, opt for one side rather than creating a short alternative segment. Ideally, create alternative roads for segments longer than 20+ meters.

These segment points do not connect to the Main Road directly but are confined to the segment itself.

Drag and drop a new Road Points Path tool and rename it accordingly, such as 'RoadPathPoints - Segment 2', recognizing it as the second segment from the finish line. Proper segment numbering aids in future AI configuration steps.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/3c043c7a-3c77-4f05-b564-dd10e73f041a)

Click the 'Create/Edit Source Points' button and begin creating points for this segment, starting at the beginning and ending at its conclusion.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/caed5fae-7860-4a42-910a-6f5ecd782d71)

Having created the second segment, we will now set up Road Points for Segment 1 as well. Drag and drop the Road Points Tool for the second segment and rename it.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/3bd27dc1-3427-4518-8f9b-92cd0a69f877)

Although the Segment starts at Point A, we initiate point creation slightly before, at Point B. This preemptive setup is necessary to use the jump platform for segment entry. To simplify AI alignment and ramp usage for segment entry, we position the segment's commencement before the ramp, guiding AI to navigate the ramp into the segment road.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/59af0352-2536-4f75-bd8a-2d7655049776)

As an example, for our track, we created a Single Main Road and two segments.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/5a8b62bf-0140-42c4-9d74-0e61f7c40694)

You can now disable the Shaded Wireframe view as it's no longer necessary. Switch back to Shaded view.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/f09e8f46-1895-48b3-89ed-f57ffe3b8f38)

# Navigation Tracks - Generating Road Points
------------------

Now, let's build AI navigation paths with the generated road points.

Select the Road Points for the Main Road and press 'Generate Road Path'. This action will create a road path object inside the project. Please move this object to the 'Road Track NavPoints Generator - MainRoad' parent for organizational purposes.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/20899b79-6681-4c46-afb8-77b82ca31ec4)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/697d01de-b717-4493-8fbf-2099cc6096d5)

Repeat the same process for the other segments.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/a80bd441-7ade-400d-9f14-2759ba07caf9)

# Navigation Tracks - Main Road: Before & After Finish Line Configuration
------------------

Go to the Nav Points Generator and assign the 'Before Finish Line' and 'After Finish Line' points from the Main Road in the hierarchy. Make sure you have selected and dragged the correct points (the first before the finish line to the 'Before Finish Line' slot, and the first after the finish line to the 'After Finish Line' slot).

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/285ee8bc-cd79-47c8-b1c2-f09455428589)

In this instance, the point before the finish line was numbered 280, and the point after the finish line was 0. Once successfully assigned, the AI road path along with road width indicators will be visible as shown below.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/34fb532f-a938-423d-90ac-16b8d511b717)

# Navigation Tracks - Alternative Roads
------------------

Multiple alternative roads for AI can be created. An alternative road will incorporate selected segments, allowing the creation of diverse routes with different segments. This variation enables AI to navigate alternative roads as well. Furthermore, you can specify which road AI should use in particular laps, useful for scenarios where shortcuts are unlocked later in the race, such as the 3rd lap.

Select the NavPoints Generator and add a new Alternative Road by pressing '+'.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/40ccd535-ecf2-4e2d-ab37-a70b7e1a03ab)

Having created a new alternative path, the main road is marked with a white line. Activate 'Display Path Preview' to visualize this alternative path's bezier curve.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/7d83f9fa-e334-4009-a953-717a8dbb46e1)

The path's color will turn Blue, overlaying the main road since no segments have been used yet, making it identical to our current main road.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/36c4576b-bf83-4fd4-baea-353b8a0ccf64)

Activate 'Use Breach' for the path to include Segment No1.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/94630ab1-0cb7-45e8-9b18-29883d02463e)

Segments are linked with the Main Road. Occasionally, the connection may not be smooth, potentially leading to suboptimal AI behavior at Segment Entry or Exit. Modifying the Entry and Exit properties can rectify this by instructing the path to connect to the main road with an offset. The image below demonstrates the exit of the segment connecting to a point within a square - we will adjust the path to utilize a further point on segment exit.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/c59e0955-60f7-4351-88ca-131b27cfb81e)

Below, we have set the path exit to use three points further along the path (an option exists to use earlier points, but in this instance, we opt to connect further on the main road to improve the junction). This adjustment ensures a smoother route for AI navigation.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/c9b19d27-4043-4abf-b3d2-9759a7882b37)

Disable the Alternative Path preview if it's no longer needed (to allow clear visibility of the Main Road and other alternative paths).

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/3df56a58-b686-4760-9eb3-e20316fc0d4e)

Create a new Alternative path by pressing the '+'' icon again and selecting the desired segments (you may use one or several segments). In the instance below, we established a second alternative road and opted to exclude the 1st segment, meaning our new path will utilize only the 2nd segment.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/8f684d11-9b53-402d-88a0-93bfa8c9bda6)

Disable the Alternative Path preview if no longer needed (to focus on the Main Road and other alternative paths).

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/3df56a58-b686-4760-9eb3-e20316fc0d4e)

This completes the setup - our AIs are now ready to compete alongside you. It's advisable to test AI behavior and fine-tune the Path Points in areas with obstacles. Typically, AI navigates very well without any adjustments needed.

# Navigation Tracks - Road Width
------------------

For every road created, it's crucial to ensure that the points are accurately placed for AI navigation without issues and that the Road Width is correctly configured. AI racers attempt to avoid each other and choose the most optimal or less optimal path based on road width. They use road width to determine where they can drive, so it's important to ensure that the road width does not exceed the actual width of the road.

Verify the Main Road and also display the Bezier for Road Alternatives to check if everything is configured correctly. In the example below, we notice that the points for alternative road 1 are set too wide - wider than the actual track.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/2f60d6b3-44e9-45be-8dad-1a92336d8d95)

Upon selecting a road point, multiple tools will be available to adjust the track.

You can move a single point manually but also move multiple points simultaneously by pressing 'Move Points to Left' or 'Move Points to Right' buttons. These buttons will move the selected point to the left or right and smoothly adjust the preceding and succeeding points as well, maintaining the track's smooth curvature. This is useful for tweaking the path for AI or adjusting the path to better avoid obstacles.

Other buttons are available for adjusting track width - press them to decrease or increase track width. Adjusting the width of a track point will also affect surrounding points.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/ce57b1ca-399c-4728-a242-fa2f9c23525b)
![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/8ac773af-f3d4-47f8-ba48-64723fe2e784)

The track width can be smoothly adjusted before the segment entrance. Ensure the correct width is set for other paths and track sections as well.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/ac8c2164-39c1-4822-826c-30fe01fbda26)

Reducing the track width significantly in areas where AI needs to navigate precisely or avoid obstacles can help AI drive without issues on the selected path. The track width, along with AI's entry and exit from segments or how it maneuvers before an obstacle, are crucial for ensuring smooth and obstacle-free AI navigation.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/bc650511-1613-400a-b938-e3f1114e973e)

If AI is expected to avoid an obstacle, ensure the road width is narrowed as well so AI does not attempt to traverse through the obstacle.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/b3447eec-01ba-442b-b610-8785a9c5bf7d)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/bb78ac1f-27b8-45db-bd39-917a36598748)

# No Respawn Points
------------------

The game utilizes road points to determine where a player should be respawned if they fall outside the track. To prevent respawning the player in mid-air where there's no track, we need to designate certain points as No Respawn zones.

Select points where the player should not be respawned and mark the checkbox as shown on the screen.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/05a5888f-b38d-4af3-a764-a6a8e2266617)

After selecting a point, it should turn red, indicating that respawning is not allowed at these points.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/c0a9d402-ad93-463d-884e-52d014e20e29)

# Navigation Tracks - Generate Paths
------------------

The final step is to generate paths. Press the 'Generate Paths' button (and any other initialization buttons if necessary).

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/99d1b1a0-4096-4ca9-a258-7cee03490d5f)

With this step completed, AI should be able to navigate the road without issues. We're now ready to move on to the final step of configuring gameplay elements for your race track.

# Final Gameplay Elements Configuration
------------------

At this point, you can proceed to the last phase of setting up your race track - configuring Item Boxes, Road Blockers, Minimap, and other gameplay elements. This concludes the setup, ensuring a fully functional and competitive race track designed for engaging gameplay and AI interaction.
