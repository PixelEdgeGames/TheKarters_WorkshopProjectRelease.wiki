# Introduction
-----------------

In this guide, you'll learn how to add new skins to existing Vehicles or create entirely new ones. Just like in the game, where you choose a Vehicle Type and then a Vehicle Color, this structured approach is mirrored in your modding project.

> **Vehicle Type (e.g., Base Vehicle)**
>> **Vehicle Color (e.g., Base Vehicle - Color Red)**

# Blender Project
-----------------

We've developed a special [Blender Tool](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/wiki/Blender) that streamlines the process, automating animation creation and export with a single click. Before integrating your vehicle model into the project, it needs to be animated and exported for in-game use.


# Unity Project

### Creating a New Vehicle Directory
-----------------

1. **Navigate to the Workshop Content Directory**: Access the Vehicles section and locate the '__Ctrl+D - New Vehicle' directory.
2. **Duplicate Directory**: Select the directory and duplicate it by pressing Ctrl+D.
3. **Rename Directory**: Rename the duplicated directory with your desired vehicle's name, categorizing the vehicle in the Main Menu.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/65de0ed7-fbe3-4a0b-9cd2-4e81e7fcf755)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/7d905765-cc51-44e5-bebc-42a6554b08ae)


### Creating a New Vehicle
-----------------

Navigate to the Vehicle Core directory and drag and drop the 'Vehicle Core' prefab onto the scene.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/014b20a0-e163-4e62-87e7-db17ab787d14)
![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/c6e51229-285e-4604-9a54-5cd917d154cf)

Rename the object on the scene with a name for your Vehicle and double-click on it to focus the editor camera on your vehicle.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/0dc08bb3-574e-4043-b5ce-f10e0cfd10e8)

Copy the Vehicle exported from the Blender tool into the BlenderExported3D directory (.fbx file will contain the 3D model along with all animations and required bones).

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/02110054-7624-4ab5-add9-c20d1914bc6c)

Optional: The exported model from Blender doesn't include suspension elements and wheels (these are configured in the Unity project). If you want a reference model that will help you set up suspension models in the engine, you can place them in a folder that will be ignored in the build (so your package won't contain unnecessary models).

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/b0ff1942-d108-4107-9f6f-70108c8a4ce3)

Drag and drop the Exported Blender 3D Vehicle Model into the Vehicle object in the scene. It should appear inside the scene object as shown below.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/8e028a28-ab69-46ec-94ab-73100f5adb44)

Select your vehicle in the scene (1) and click 'Init Model' in the inspector (2) - it should initialize all required elements for the vehicle. Please check the console to ensure there are no errors (3) (clear the console before pressing Init Model to see if any errors appear).

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/159bc857-2d2e-4606-aa70-5f3c760220be)

After pressing the button, all empty references in the inspector should be filled as shown below.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/561a68cf-2537-4506-9872-365caa3fc9e6)

You can also set core vehicle properties in the inspector. Wheels will change their position and size based on the properties type:
1. Boost Tilt Angle - determines how much the front part of the body should move up during the boost effect.
2. Vehicle Type - select if your vehicle has 2, 3, or 4 wheels.
3. Wheel Size front/back - select wheel sizes for the vehicle.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/64abfd64-88b9-46e8-b091-e8acbe72c1cd)

After successful initialization - drag and drop the vehicle into the Gameplay Prefab directory and choose the 'Prefab Variant' option. 
This prefab is the main vehicle logic prefab that will be used for all vehicle color variations.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/b22a4c35-701b-444a-bfd0-d36d3961161b)

### Editing Vehicle Gameplay Prefab
-----------------

The vehicle gameplay prefab is the main logic object for all color variants of the vehicle. If you want to edit the vehicle properties or suspension, it is best to do it in the following way:

Drag and drop the gameplay prefab onto the scene.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/3ccd6656-24b8-42ff-9454-6c598c34d376)

Right Click->Prefab->Unpack

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/ce1c5b80-73ec-4fd9-b502-0d6cc50fe478)

Now you can edit all vehicle properties and change its suspension or stickers as needed. (you can see a small + icon on your kart model)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/338896b8-bba8-4668-adf8-059abca3669c)

If you want to finish edits and save this prefab again - you need to drag and drop it into the gameplay prefab directory to replace the old prefab. 
Select Replace Anyway -> Prefab Variant

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/af6146e8-c532-4ba9-b801-a75e6c89d0b5)
![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/f2e4b1a3-db51-4e52-b0ad-8e7d5ef8af8b)

### Creating Initial Color Variation
-----------------
We need to create the first color variant that we will use for any of the future color variants. To do that, please drag and drop the Gameplay Prefab onto the scene.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/1b186735-cd9f-4c65-8690-dd498e289a23)

The above gameplay prefab will be used to create the initial color variant for all our future variants.
Please drag and drop the prefab from the scene into the '__Ctrl+D - New COLOR' vehicle directory to create the initial color variant. Choose 'Prefab Variant' in the dialog.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/ec23295d-869c-47f7-a746-8ed81e55d478)

Congratulations - you created the initial color variant! You can delete the gameplay prefab from the scene and move to the next section:

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/dbc3cbc0-2c91-4134-a703-b81205ef9c14)

### Creating Color Variants 
-----------------


To create a color variant for an existing vehicle, you simply need to duplicate the directory and assign new materials.

1. **Duplicate '__Ctrl+D - New COLOR' Directory**: Duplicate using Ctrl+D.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/88a6bd3c-92bd-433e-a91f-494031d3a4c2)

2. **Rename Directory**: Assign it an appropriate name.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/f3f0516e-306f-4709-8dec-0f851790c4c6)

3. Drag and drop the vehicle variant onto the scene.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/e7ae2269-73bd-499a-86b2-6c9e52167299)

Create and assign a new material to the variant. Right-click in the variant directory, choose Create->Material.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/874d5b81-5393-489b-b89f-89035c8ca5a1)

Select the Material and assign the correct textures.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/e35f553d-14be-4e69-8537-3333bc607b1b)

Drag & Drop the material onto your vehicle (you can edit the material and textures at any time).

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/82a7ac4e-7691-4f7f-8da0-00f7b6e30f8b)

Save the color variant by dragging it back onto the original color variant prefab (you can find the prefab in the project by clicking Select). Ensure you are editing the Color variant prefab and not the gameplay prefab! (the directory should be inside Color Variants).

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/9679f5d6-5f0c-4424-95eb-93e55a489435)

And that is all. You can delete the color variant from the scene.
