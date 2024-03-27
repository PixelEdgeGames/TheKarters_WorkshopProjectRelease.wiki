Prev: [New Characters Character Skins](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/wiki/New-Characters-Character-Skins)
***

# Introduction
-----------------

In this guide, you'll learn how to add new skins to existing Vehicles or create entirely new ones. Just like in the game, where you choose a Vehicle Type and then a Vehicle Color, this structured approach is mirrored in your modding project.

> **Vehicle Type (e.g., Base Vehicle)**
>> **Vehicle Color (e.g., Base Vehicle - Color Red)**

# Blender Project
-----------------

We've developed a special [Blender Tool](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/wiki/Blender) that streamlines this process, automating animation creation and export with a single click. Before integrating your vehicle model into the project, it needs to be animated and exported for in-game use.


# Unity Project

### Creating a New Vehicle Directory
-----------------

1. **Navigate to Workshop Content Directory**: Access the Vehicles section and locate the '__Ctrl+D - New Vehicle' directory.
2. **Duplicate Directory**: Select the directory and duplicate it by pressing Ctrl+D.
3. **Rename Directory**: Rename the duplicated directory with your desired vehicle's name, which will categorize the vehicle in the Main Menu.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/65de0ed7-fbe3-4a0b-9cd2-4e81e7fcf755)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/7d905765-cc51-44e5-bebc-42a6554b08ae)


### Creating a New Vehicle
-----------------

Navigate to Vehicle Core directory and drag and drop 'Vehicle Core' prefab on scene

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/014b20a0-e163-4e62-87e7-db17ab787d14)
![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/c6e51229-285e-4604-9a54-5cd917d154cf)

Rename object on scene with a name for your Vehicle and double click on it to focus editor camera on your vehicle

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/0dc08bb3-574e-4043-b5ce-f10e0cfd10e8)

Copy Vehicle exported from Blender tool into BlenderExported3D directory (.fbx file will contain 3D model along with all animations and required bones) 

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/02110054-7624-4ab5-add9-c20d1914bc6c)

Optional: Exported model from Blender doesn't have supension elements and wheels (they are configured in Unity project). If you want to have reference model that will help you to setup supension models in engine you can put them in folder that will be ignored in the build (so your package won't contain uncessary models)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/b0ff1942-d108-4107-9f6f-70108c8a4ce3)

Drag and drop Exported Blender 3D Vehicle Model into Vehicle object in scene. It should appear inside scene object like in screen below

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/8e028a28-ab69-46ec-94ab-73100f5adb44)

Select your vehicle in scene (1) and click 'Init Model' in inspector (2) - it should initialize all required elements for vehicle. Please check console to see if there are no any errors (3) (clear console before pressing Init Model to see if any errors appear)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/159bc857-2d2e-4606-aa70-5f3c760220be)

After Pressing button all empty references in inspector should be filled like in screen below

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/561a68cf-2537-4506-9872-365caa3fc9e6)

You can set core vehicle properties in inspector as well. Wheels will change their position and size based on properties type
1. Boost Tilt Angle - how much the front part of the body should move up during boost effect.
2. Vehicle Type - choose if your vehicle has 2,3 or 4 wheels
3. Wheel Size front/back - select wheel sizes for vehicle

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/64abfd64-88b9-46e8-b091-e8acbe72c1cd)

After succesfull initialization - drag and drop vehicle into Gameplay Prefab directory and choose 'Prfab Variant' option. 
This prefab is thhe main vehicle logic prefab that will be used for all vehicle color variations.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/b22a4c35-701b-444a-bfd0-d36d3961161b)

### Editing Vehicle Gameplay Prefab
-----------------

Vehicle gameplay prefab is the main logic object for all color variants for vehicle. If you want to edit the vehicle properties or suspension it is best to do it in a way below:

Drag and drop gameplay prefab to scene

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/3ccd6656-24b8-42ff-9454-6c598c34d376)

Right Click->Prefab->Unpack

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/ce1c5b80-73ec-4fd9-b502-0d6cc50fe478)

Now you can edit all vehicle properties and change its suspension or stickers if needed. (you can see smal + icon on your kart model)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/338896b8-bba8-4668-adf8-059abca3669c)

If you want to finish edits and save this prefab again - you need to drag and drop it to gameplay prefab directory to replace old prefab. 
Select Replace Anyway -> Prefab Variant

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/af6146e8-c532-4ba9-b801-a75e6c89d0b5)
![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/f2e4b1a3-db51-4e52-b0ad-8e7d5ef8af8b)

### Creating Initial Color variation
-----------------
We need to create first color variant that we will use for any of the future color variants. To do that please drag and drop Gameplay Prefab on scene.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/1b186735-cd9f-4c65-8690-dd498e289a23)

Above gameplay prefab will be used to create initial color variant for all our future variants.
Please drag and drop prefab from scene into '__Ctrl+D - New COLOR' vehicle directory to create initial color variant. Choose 'Prefab Variant' on dialog

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/ec23295d-869c-47f7-a746-8ed81e55d478)

Congratulations - you created initial color variant! You can delete the gameplay prefab on scene and move to the next section:

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/dbc3cbc0-2c91-4134-a703-b81205ef9c14)

### Creating Color Variants 
-----------------


If you want to create color variant for existing vehicle you simply need to duplicate directory and assign new materials.

1. **Duplicate '__Ctrl+D - New COLOR' Directory**: Duplicate using Ctrl+D.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/88a6bd3c-92bd-433e-a91f-494031d3a4c2)

2. **Rename Directory**: Give it an appropriate name.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/f3f0516e-306f-4709-8dec-0f851790c4c6)

3. Drag and drop vehicle variant to scene

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/e7ae2269-73bd-499a-86b2-6c9e52167299)

Create and assign new material to variant. Right click in variant directory, choose Create->Material

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/874d5b81-5393-489b-b89f-89035c8ca5a1)

Select Material and assign correct textures

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/e35f553d-14be-4e69-8537-3333bc607b1b)

Drag & Drop material on your vehicle (you can edit material and textures anytime)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/82a7ac4e-7691-4f7f-8da0-00f7b6e30f8b)

Save color variant by dragging it back on original color variant prefab (you can find the prefab in project by clicking Select). Ensure you are editing Color variant prefab and not gameplay prefab! (directory should be inside Color Variants)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/9679f5d6-5f0c-4424-95eb-93e55a489435)

And that is all. You can delete color variant from scene.
