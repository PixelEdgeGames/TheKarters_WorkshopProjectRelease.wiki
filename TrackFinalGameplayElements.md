# Introduction
------------------
This is the final part of the Map Race Track configuration. In this step, we will use navigation points configured in the previous section, so ensure you have configured the navigation points on the track before proceeding.

# Item Boxes
------------------

For the best gameplay experience, Item Boxes should be strategically placed to balance the frequency of item availability to players. Here are some suggestions for placement:
* The first Item Boxes should be placed approximately 500m AFTER the finish line (a range of 400-600m is also acceptable).
* Subsequent Item Boxes should be placed EVERY 1000m from the previous one.
* The last Item Boxes should be placed 1500m BEFORE the finish line.

Placing the last set of item boxes 1500m before the finish line ensures players will still have a chance to use items, but these items won't significantly affect the race outcome as using an item just before the finish line might. Thus, the last item boxes should not follow the 1000m interval but should instead be 1500m before the finish line.

For a track length of 5500m, the item boxes should be placed as follows:
1st - 500m, 2nd - 1500m (+1000), 3rd - 2500m (+1000), 4th - 4000m (1500m before the Finish Line)

To gauge distances on the track, we can refer to the Road Nav Points generated in the previous step. After generation, they contain information about the distance from the finish line:

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/9cc1d7ad-b415-4694-b0b8-1517bce390b4)

Locate the position where the track is 500m long. It is a good rule of thumb that players should be able to see item boxes from a distance. If the 500m mark is just after a corner, consider placing it slightly earlier or further than 500m so players will have a visual on them for a while.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/99d1cdb9-ba6c-400c-8562-b316b6c75283)

Drag & Drop the Item Box Separator onto the scene or duplicate an existing one using CTRL+D.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/2a0c653f-6f50-4084-bf0e-9884f3d33135)

Move the Item Box & Separator object to the target position and align the quad on the track, setting its orientation to be perpendicular to the race track.

If there are more item boxes in the separator line than needed, disable the unused item boxes in the hierarchy. Start disabling/enabling from the last item boxes in the Hierarchy. The Item Boxes will be automatically separated and aligned in the next steps.

In the example below, you can see that 2 item boxes are outside of the track (there are too many in the separator) - select them and disable them.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/86284075-9eb8-4799-a465-2e317b0fb617)

The final step is to align their height to the race track. Click on the 'Refresh Item Boxes' Positions button to refresh their separation and raycast the ground below them to set their height accordingly.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/227eee66-08e0-4408-a6d3-29331566f731)

After clicking the button, ensure they are aligned correctly on the ground. It's important to align them on the ground after moving them to ensure players will be able to drive through them (and they won't be above or below the track).

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/19709177-8f5a-4e87-b5b1-cc6dacd71dc3)

And that's all. Move the next Item Boxes Separator pack onto the scene or CTRL+D the current one and move them to the next position. 
You can place multiple item box lines in parts of the track (for example, on alternative routes you will need to place item boxes for players driving on my road and others for players on alternative routes).

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/f07d1b55-5134-4db3-9128-3ae34c165df4)

# Jump Triggers - AI
------------------

Jump Triggers are used to signal AI players to perform a trick at a specific spot. The AI algorithm doesn't try to determine where to perform jump-tricks, and often it will successfully perform a trick because of the way they drive. However, to improve AI performance on the track, we can ensure they will always perform a trick-jump in certain areas to gain extra speed from a boost landing, just as players do.

You can force an AI Player to make a jump-trick, but sometimes you may want to stop AI players from jumping. In such cases, you can also place a trigger.

If you want to force an AI jump-trick in a specific place, enable the trigger and move it to the target position, orienting and scaling it so when the AI drives through it, it will perform a jump-trick. Place it slightly before the target jump.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/08e33cae-b071-48dc-97c9-81732153c7ef)

To place more jump-triggers, duplicate one using CTRL+D.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/17d29a05-a9de-4ef6-9c5f-91b8bd136bfa)

# Big Fall Down - Very Long Animation Trick Triggers
------------------

Characters have very long animations for performing trick-jumps that last for 2 or even 3 seconds. A character can perform these tricks only in spots where they will be in the air for a long enough time to complete the trick. To inform the game that a character can perform this really cool and long trick, we need to place a special trigger on the race track.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/90544cda-ceba-4b47-8ec3-93d7f6b2b771)

# Road Blockers
------------------

### Introduction & Examples

The game supports a cool feature to place environment meshes, like a Gate, to block an alternative route and remove this obstacle, making the alternative route drivable only after the 1st lap. 

This feature adds a lot to the gameplay because players will need to drive using the main road only during the 1st lap, and from the 2nd lap onwards, they can use the alternative route since its entrance won't be blocked anymore.

You can design the blocker to be impossible to jump over or leave a very small possibility that players with enough skill will be able to jump over the obstacle in the 1st lap, even though it is unlocked in later laps.

Players can use Teleport Dash to jump through the barrier during teleportation, but no additional setup is required to support that.

For example, in the Molten Mile track, we are blocking this shortcut during the 1st and 2nd laps (it is unlocked during the 3rd lap). In this case, it is possible to jump over the blockers with enough speed and skill.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/abe44a06-94ec-4cc2-96ba-87c197358d67)

Other examples:

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/d4febc6b-20db-4135-8448-dd30040f666a)

In this case, the time gain that player would get after jumping over the obstacle would be too big. That's why we ensured it won't be possible to jump over this obstacle.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/89cd5be6-a539-439a-9eb8-0d4f69bc45be)

### Setting Up Road Blockers

Setting up road blockers is straightforward - we just need to place colliders and visual environment in the target parent, and these objects will be disabled in the 2nd/3rd/4th+ laps.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/ddd53d0e-dc6f-4487-9242-26c85361e972)

If we want to block the road in a way that this blocker will be removed in the 2nd lap, we need to create the blocker inside the 'RoadBlockers Hidden from hud lap nr 2/3' object, as shown in the screen below.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/14a883be-e7eb-4b72-bd33-f03b197dee63)

Let's create the main colliders that will block the players from going through it. Ensure these colliders don't have any gaps that players can use to go through it.
In the example below, I created 2 large 3D Cubes and stretched them across the alternative entrance. When your Gate has environment meshes like columns or other elements, add a MeshCollider to each of them as well.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/5718fba2-95a7-422a-865e-436e0d3ce1fb)

We can disable the MeshRenderers on our Colliders so they won't block our view.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/db1db96d-c2bd-44a8-9f59-2f6652e8a9c1)

Now, let's create our blocker visuals so players will know that they can't drive there right now. Add a 'Mesh Collider' component to each visual mesh as well.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/4b6ce5dd-ea73-42d1-8a80-e51f7733c067)

Our road blockers now contain 2 solid Cubes to ensure that players won't be able to find a small hole inside the blocker environment + we have created an environment to present our blocker (with MeshColliders added as well).

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/045f2eb8-85bc-4302-b48a-85908947cc85)

### Road Blockers - AI Path Navigation

If the road is blocked by a road blocker, we need to inform the AI that they can't use the segment path if it is blocked.

In the example below, 'Segment 2' of the road Path is blocked by the road blocker. Select the blocker parent where this blocker is created and in the inspector, ensure that 'Segment 2' is affected and AI won't be able to drive through it until this blocker disappears in the 2nd lap.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/eeeef38e-1ede-4ab4-bcfe-d4aed620733a)

# Minimap
------------------

This is the final step of the track creation - generating a minimap for our race track!

The process is straightforward - in the hierarchy, you will find the MinimapRoadRender object, and within that object, you will find '__Put 3D Models HERE'. As the name suggests, we will drag and drop our road models inside that object so the minimap will include them.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/7ff9cad7-7313-4255-9ea6-a5fd036f538e)

Duplicate your road model and drag and drop your model inside the '__PUT 3D Models HERE' parent. 
It's important that you don't change the road's position from the original currently in the environment, so our minimap will render the road exactly where it is in the environment.

Note that the scene view will change, and only the road from the minimap will be rendered. 
When you select any other object other than the minimap or its child, then the scene view will return to normal.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/f6463d68-4ab6-4f09-a7ca-004afc13cadc)

Drag and drop the minimap road material on the track to assign the default color for our road on the minimap. If your minimap has alternative roads and the meshes are separated, then you can drag and drop the 'Shortcut Color' material on the alternative road to improve clarity on the minimap. You can also use any other color or texture on the road if you want.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/8e71d17d-2822-4fba-83b5-8e9d97751d0e)

### Changing Position and Size of Minimap

We need to align our camera so it will cover the whole race track - Minimap Road Render Base. Use tools selected in the inspector to change the minimap size and move its position so it will cover the entire race track. (you can press and hold on X/Y position and drag the mouse to move it smoothly)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/b8423ed9-220b-489d-84f8-0ea4a058f5af)

As you can see in the example below, the road is inside the minimap square after changing parameters in the inspector.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/bf28cb7f-3284-4e40-a30f-d9bbe9b770af)

### Generating Minimap

Press the 'Render Minimap' button in the inspector to generate the minimap. An Open Directory dialog will appear - by default, your scene directory will be selected, and it is suggested to save it there - choose that directory.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/4e8f4013-c351-4c7a-a0f2-d8f071669d66)

After a few seconds, you should see a dialog indicating that the minimap generation was successful, and you should see the rendered minimap in the Game View as well (in a small box).

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/0ab6ba04-3ce9-4265-b089-8d8b6ebaf1ca)

Press Ctrl + S or File->Save to save the scene. The minimap is ready!

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/e236387b-a51a-4ab2-9d77-1a4be28d8f24)

You can find your minimap PNG file by clicking on the MinimapInfo object or by navigating directly to the scene folder. The minimap image has the finish line rendered inside & it takes into account layered road meshes with correct borders rendering. You can edit the minimap further in 2D software if you want to, but do not change the minimap position or alignment inside.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/db44b03f-fdc0-4817-b15a-47c472e60ee8)
