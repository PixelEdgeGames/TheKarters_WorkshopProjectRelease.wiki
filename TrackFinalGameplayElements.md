# Introduction
------------------
This is final part or Map Race Track configuration. In this step we will use navigation points configured in previous section so ensure you configured the navigation points in the track before this step.

# Item Boxes
------------------

For best gameplay experience Item Boxes should be placed in a specific way to avoid giving the players items too often or too rare.
You should place the item boxes with this suggestions:
* First Item Boxes should be placed around 500m AFTER the finish line (400-600m are good as well)
* Next ItmeBoxes should be placed EVERY 1000m from the previous one
* Last Item Boxes should be placed 1500m BEFORE finish line 

Placing item boxes 1500m before finish line will ensure player will still have a chance to use item, but items won't affect the race result as much as getting and using item just before finish line. So last item boxes should not be placed 1000m after previous one, but 1500m before finish line.

So if the Track length is 5 500, item boxes should be placed:
1st - 500m, 2nd - 1 500 (+1000), 3rd - 2 500 (+1000), 4th - 4 000 (Finish Line -1500)

To get an idea about distances on track, we can use Road Nav Points generated in previous step. After generation they contain information about distance from finish line:

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/9cc1d7ad-b415-4694-b0b8-1517bce390b4)

Lets find the position where 500m of track is. It is good rule of thumb that players will be able to see item boxes from far away, so if the 500m~ distance is just after the corner, please consider placing it a little eariel or further away than 500m so players will be able to see them for some time.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/99d1cdb9-ba6c-400c-8562-b316b6c75283)

Drag & Drop Item Boxes seperator on scene or duplicate existing one using CTRL+D

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/2a0c653f-6f50-4084-bf0e-9884f3d33135)

Move the Item Box & Seperator object to target position and align the quad on track and set this parent orientation so it will be perpendicular to race track. 

If there are move item boxes in the seperator line than needed, disable not used item boxes in hierarchy. Disable/Enable starting from the last itemboxes in Hierarchy. Item Boxes will be automatically seperated and aligned in next steps.

In the example below you can see that 2 item boxes are outside of the track (there are too many in the seperator) - select them and disable them

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/86284075-9eb8-4799-a465-2e317b0fb617)

Final Step is to align their height to the race track. Please click on button 'Refresh Item Boxes' Positions to refresh their seperation and raycast ground below them to set their height as well

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/227eee66-08e0-4408-a6d3-29331566f731)

After clicking the button you can see they are not aligned correctly on the ground. It is important to align them on ground after moving them to ensure players will be able to drive through them (and they wont be above or below the track)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/19709177-8f5a-4e87-b5b1-cc6dacd71dc3)

And that is all, Move the next Item Boxes Seperator pack on scene or CTRL+D current one and move them to next position. 
Of course you can place multiple item box lines in the part of the track (for example on alternative road you will need to place item boxes for players that are driving on my road and another ones for players on alternative road)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/f07d1b55-5134-4db3-9128-3ae34c165df4)


# Jump Triggers - AI
------------------

Jump Triggers are used for AI to tell the AI players to perform trick in this very spot. AI alogorithm doesn't try to determine where to perform jump-trick and a lot of times it will succesfully perform trick because of the way they drive, but to make the AI a little better on the track we can ensure they will always perform trick-jump in some track areas to ensure they will gain extra speed from boost landing - just as players.

You can force AI Player to make jump-trick but sometimes you may want to stop AI players from jumping, you can place the trigger for this reason as well.

If you want to force AI jump-trick in specific place, please enable the trigger and move it to target position, orient and scale so when the AI drive through it, he will know to jump-trick. You can place it a little before target jump.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/08e33cae-b071-48dc-97c9-81732153c7ef)

To place more jummp-triggers, duplicate it using CTRL+D

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/17d29a05-a9de-4ef6-9c5f-91b8bd136bfa)


# BigFall Down - Very long animation trick triggers
------------------

Characters have very long animations during performing trick-jump that will last for 2 or even 3 seconds. Character can perform these trick only on spots where he will be in air for really long time to have enough time in air to finish the trick. To make the game know that character can perform this really cool and long trick, we need to let it know by placing special trigger on race track.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/90544cda-ceba-4b47-8ec3-93d7f6b2b771)

# Road Blockers
------------------

### Introduction & Examples

The game is supporting really cool feature to place environment meshes like Gate to block alternative road and remove this obstacle making the alternative possible to drive only after 1st lap. 

This feature adds a lot to the gameplay because player will need to drive using main road only during 1st lap and on 2nd lap he will be able to use alternative road because this road entrance won't be blockedd anymore.

You can design this blocker to be impossible to jump over, or leave a very-very small possibility that players with enough skill will be able to jump over the obstacle in 1st lap even tho it is unlocked in 2nd/3rd lap.

Players can use Teleport Dash to jump through the barrier during teleportation, but no additionall setup is required to support that.

For example in Molten Mile track we are blocking this shortcut during 1st and 2nd lap (it is unlocked during 3rd lap). In this case it is possible to jump over the blockers with enough speed and skill

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/abe44a06-94ec-4cc2-96ba-87c197358d67)

Another examples

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/d4febc6b-20db-4135-8448-dd30040f666a)

In this case the time gain that player will get after jumping obstacle over would be too big, that's why we ensured it won't be possible to jump over this obstacle

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/89cd5be6-a539-439a-9eb8-0d4f69bc45be)

### Setting Up Road Blockers

Setting road blockers is very easy - we just need to place colliders and visual environment in target parent and these object will be disabled in 2nd/3rd/4th+ lap

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/ddd53d0e-dc6f-4487-9242-26c85361e972)

If we want to block the road in a way that this blocker will be removed in 2nd lap - we need to create blocker inside 'RoadBlockers Hidden from hud lap nr 2/3' object like in screen below. 

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/14a883be-e7eb-4b72-bd33-f03b197dee63)

Lets Create main colliders that will block the players to go through it. Ensure these colliders don't have any gaps that player can use to go through it.
In the example below I created 2 big 3D Cubes and stretched them in alternative entrance. When your Gate will have enviro meshes like columns or other elements - add to each of MeshRenderer collider as well (MeshCollider)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/5718fba2-95a7-422a-865e-436e0d3ce1fb)

We can disable MeshRenderers on our Colliders so they won't block our view

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/db1db96d-c2bd-44a8-9f59-2f6652e8a9c1)

Now lets create our blocker visuals so player will know that he can't drive there right now. Add 'Mesh Collider' component to each visual meshes as well 

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/4b6ce5dd-ea73-42d1-8a80-e51f7733c067)

Our road blockers contains now 2 solid Cubes to make sure that player won't be able to find small hole inside blocker environemnt + we have created environemnt to present our blocker (with MeshColliders added as well)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/045f2eb8-85bc-4302-b48a-85908947cc85)


### Road Blockers - AI Path Navigation

If the road is blocked by road blocker we need to inform AI that they can't use the segment path if it is blocked.

In the example below 'Segment 2' of road Path is blocked by the road blocker. Select the blocker parent where this blocker is created and in the inspector check that 'Segment 2' is affected and AI won't be able to drive throgh it until this blocker dissapear in 2nd lap

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/eeeef38e-1ede-4ab4-bcfe-d4aed620733a)


# Minimap
------------------

This is the final step of the track creation - we need to generate minimap for our race track!

The process is really simple - in hierarchy you will find MinimapRoadRender object and inside that object you will find '__Put 3D Models HERE' : as name suggest we will drag and drop our road models inside that object so minimap will have them

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/7ff9cad7-7313-4255-9ea6-a5fd036f538e)

Duplicate your road model and drag and drop your model inside '__PUT 3D Models HERE' parent . 
It is important that you don't change the road position from the original that is currently in environment, so our minimap will render the road excatly where the road in environment is currently.

Notice that the scene view will change and only this road from minimap will be rendered. 
When you select any other object other than minimap or its child, then scene view will return to normal

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/f6463d68-4ab6-4f09-a7ca-004afc13cadc)

Drag and drop minimap road material on the track to assign default color for our road on minimap. If your minimap have alternative roads and meshes are seperated, then you can drag and drop 'Shortcut Color' material on alternative road to improve clarity on minimap. You can also use any other color or texture on roaad if you want.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/8e71d17d-2822-4fba-83b5-8e9d97751d0e)

### Changing Position and Size of Minimap

We need to align our camera so it will cover the whole race track - Minimap Road Render Base and use tools selected in inspector to change minimap size and move its position so it will cover the whole race track. (you can press and hold on X/Y position and drag the mouse to move it smoothly)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/b8423ed9-220b-489d-84f8-0ea4a058f5af)

As you can see in the example below, the road is inside minimap square after changing parameters in inspector

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/bf28cb7f-3284-4e40-a30f-d9bbe9b770af)


### Generating Minimap

Press 'Render Minimap' button in the inspector to generate minimap. Open Directory dialog will appear - by default your scene directory will be selected and it is suggested to save it there - choose that directory.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/4e8f4013-c351-4c7a-a0f2-d8f071669d66)

After a few seconds you should see dialog information that minimap generation was sucessfull and you should see rendered minimap in Game View as well (small box)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/0ab6ba04-3ce9-4265-b089-8d8b6ebaf1ca)

Press Ctrl + S or File->Save to save scene. Minimap is ready!

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/e236387b-a51a-4ab2-9d77-1a4be28d8f24)

You can find your minimap PNG file by Clicking on MinimapInfo object or by navigating to scene folder directly. Minimap image has rendered finish line inside & it is taking into account layered road meshes with correct borders rendereing. You can edit minimap further in 2D software if you want to, but do not change minimap position or aligenement inside.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/db44b03f-fdc0-4817-b15a-47c472e60ee8)

