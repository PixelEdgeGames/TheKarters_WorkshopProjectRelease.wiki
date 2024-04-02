# Introduction
------------------
This is the final section for setting up your Race Track Map. Before moving forward, make sure you've already set up the navigation points as covered in the previous steps.

# Item Boxes
------------------

For an optimal gaming experience, it's essential to place Item Boxes thoughtfully to ensure players get items at a balanced rate. Here are recommendations for their placement:
* Position the first set of Item Boxes about 500m AFTER the finish line. A variation between 400-600m is acceptable.
* Place additional Item Boxes at 1000m intervals from the previous set.
* Situate the final set of Item Boxes 1500m BEFORE the finish line.

By placing the last set of item boxes 1500m before the finish line, players can still utilize items towards the end of the race without these items overly influencing the race's outcome, as could happen with items used right before crossing the finish line. Hence, the last item boxes break from the 1000m placement rule to be 1500m before the finish line.

For a track measuring 5500m, the placement should be as follows:
1st - 500m, 2nd - 1500m (+1000), 3rd - 2500m (+1000), 4th - 4000m (1500m before the Finish Line)

To determine distances along the track, reference the Road Nav Points created earlier. These points give information on distances from the finish line:

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/9cc1d7ad-b415-4694-b0b8-1517bce390b4)

Find where the track extends to 500m. It's preferable for players to spot Item Boxes from afar. If the 500m mark falls right after a curve, adjust the placement to slightly before or beyond 500m to enhance visibility for players.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/99d1cdb9-ba6c-400c-8562-b316b6c75283)

Drag & Drop the Item Box Separator into the scene or replicate an existing one with CTRL+D.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/2a0c653f-6f50-4084-bf0e-9884f3d33135)

Reposition the Item Box & Separator object to your chosen location on the track, ensuring it is perpendicular to the direction of the race.

Should the separator line include more item boxes than necessary, deactivate the extras in the hierarchy. Start this process with the last boxes listed. The Item Boxes will then automatically adjust and align properly.

In the example below, notice that 2 item boxes are off the track due to the separator containing too many - deselect these to deactivate.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/86284075-9eb8-4799-a465-2e317b0fb617)

The final adjustment is setting their height to match the track. Use the 'Refresh Item Boxes' Positions button to update their spacing and utilize a raycast to determine their height accurately.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/227eee66-08e0-4408-a6d3-29331566f731)

Check their alignment on the track after this adjustment. It's crucial they're correctly aligned to ensure players can interact with them as intended.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/19709177-8f5a-4e87-b5b1-cc6dacd71dc3)

Continue with the next set of Item Boxes by duplicating the current setup or bringing in a new separator pack, placing it at the next designated spot. For tracks with alternative routes, you'll need to arrange item boxes accordingly for players on different paths.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/f07d1b55-5134-4db3-9128-3ae34c165df4)

# Jump Triggers - AI
------------------

Jump Triggers signal AI players to execute a trick at certain spots. The AI doesn't autonomously decide where to perform jump tricks; however, it often successfully does due to their driving pattern. To enhance AI performance, these triggers can ensure AI consistently performs trick jumps in specified areas, gaining extra speed from boost landings just like players.

To compel an AI player to execute a jump trick in a specific area, activate the trigger, position it accordingly before the jump spot, and ensure it's correctly oriented and scaled so the AI will perform a jump trick upon driving through it.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/08e33cae-b071-48dc-97c9-81732153c7ef)

For additional jump triggers, simply duplicate an existing one with CTRL+D.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/17d29a05-a9de-4ef6-9c5f-91b8bd136bfa)

# Big Fall Down - Very Long Animation Trick Triggers
------------------

Characters feature extended animations for performing trick jumps lasting 2 to 3 seconds. Such tricks are only feasible in locations that provide enough air time for the complete animation. To indicate to the game where these elaborate tricks can be performed, place a special trigger on the race track.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/90544cda-ceba-4b47-8ec3-93d7f6b2b771)

# Road Blockers
------------------

### Introduction & Examples

The game introduces a feature allowing environment meshes, like Gates, to block alternative routes, which are only removed and make the route drivable after the desired lap (for example after the first lap).

This adds depth to gameplay as it requires players to stick to the main road for the first lap, with alternative routes opening up in subsequent laps.

Blockers can be designed as either completely impenetrable or slightly surmountable, giving skillful players a challenge to overcome in the first lap, though officially they open in later laps.

For instance, the Molten Mile track blocks a shortcut during the first and second laps, opening it on the third lap. It's possible, with enough speed and skill, to jump over the blockers.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/abe44a06-94ec-4cc2-96ba-87c197358d67)

Other examples demonstrate strategic blocker placement to influence player navigation and challenge.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/d4febc6b-20db-4135-8448-dd30040f666a)

In scenarios where bypassing a blocker would provide a significant time advantage, ensure it's not possible to jump over.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/89cd5be6-a539-439a-9eb8-0d4f69bc45be)

### Setting Up Road Blockers

The setup for road blockers is straightforward: place colliders and visual elements in the designated parent object. These will be automatically disabled in laps 2, 3, and beyond.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/ddd53d0e-dc6f-4487-9242-26c85361e972)

To configure a blocker that disappears in the second lap, position it within the 'RoadBlockers Hidden from hud lap nr 2/3' object.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/14a883be-e7eb-4b72-bd33-f03b197dee63)

Construct primary colliders to prevent players from bypassing the blocked path, ensuring no gaps exist that could be exploited.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/5718fba2-95a7-422a-865e-436e0d3ce1fb)

It's practical to disable MeshRenderers on our Colliders to maintain a clear view of the track.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/db1db96d-c2bd-44a8-9f59-2f6652e8a9c1)

Next, create visuals for our blockers to signal to players that the route is currently inaccessible. Add a Mesh Collider component to each visual mesh as well.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/4b6ce5dd-ea73-42d1-8a80-e51f7733c067)

This approach results in a robust blockade, combining solid cubes for physical barriers and environmental visuals to signify the obstruction.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/045f2eb8-85bc-4302-b48a-85908947cc85)

### Road Blockers - AI Path Navigation

If a road is blocked, it's necessary to inform AI they cannot use the segment if it's obstructed.

In the example below, 'Segment 2' is obstructed by a road blocker. Select the parent object of this blocker and, in the inspector, specify that 'Segment 2' is affected, preventing AI from navigating through it until the blocker is removed in the second lap.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/eeeef38e-1ede-4ab4-bcfe-d4aed620733a)

# Minimap
------------------

The last step in creating your track is generating a minimap!

Within the hierarchy, locate the MinimapRoadRender object, specifically the '__Put 3D Models HERE' sub-object. This is where we'll place our road models to include them in the minimap.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/7ff9cad7-7313-4255-9ea6-a5fd036f538e)

Copy your road model and place it within the '__PUT 3D Models HERE' parent, ensuring its location matches the original in the environment for an accurate minimap representation.

Note that selecting the minimap or its children will alter the scene view to focus solely on the minimap road. Selecting outside these objects returns the view to normal.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/f6463d68-4ab6-4f09-a7ca-004afc13cadc)

Apply the minimap road material to your track model to set the default color. If your track features distinct alternative routes, the 'Shortcut Color' material can enhance clarity on the minimap. You're also free to customize the road color or texture as desired.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/8e71d17d-2822-4fba-83b5-8e9d97751d0e)

### Adjusting Minimap Position and Size

Adjust the camera to encompass the entire track - Minimap Road Render Base. Change the minimap size and reposition it using the tools in the inspector to ensure it captures the whole track.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/b8423ed9-220b-489d-84f8-0ea4a058f5af)

The road should fit within the minimap boundaries as illustrated below after adjustments.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/bf28cb7f-3284-4e40-a30f-d9bbe9b770af)

### Generating the Minimap

Hit the 'Render Minimap' button in the inspector to start the minimap creation. Select the scene directory when prompted by the Open Directory dialog - it's recommended to save there.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/4e8f4013-c351-4c7a-a0f2-d8f071669d66)

You'll see a confirmation dialog once the minimap is successfully generated, and the rendered minimap will also appear in the Game View.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/0ab6ba04-3ce9-4265-b089-8d8b6ebaf1ca)

Save your scene (Ctrl + S or through the File menu). Your minimap is now complete and ready for integration.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/e236387b-a51a-4ab2-9d77-1a4be28d8f24)

Access your minimap PNG file by clicking on the MinimapInfo object or navigating directly to the scene folder. The minimap includes detailed rendering of the finish line and accounts for layered road meshes accurately. If necessary, further edits can be made using 2D software, but avoid altering the minimap's position or alignment within the game.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/db44b03f-fdc0-4817-b15a-47c472e60ee8)
