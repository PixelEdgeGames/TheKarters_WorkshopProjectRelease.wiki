Prev: [Project Structure & Tools](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/wiki/Project-Structure)
***
# Introduction

In this guide, you'll learn how to add new skins to existing characters or create entirely new ones. Just like in the game, where you choose a Character Type, then a Character Outfit, and finally a Character Outfit Color, this structured approach is mirrored in your modding project.

> **Character Type (e.g., Mia Character)**
>> **Character Outfit (e.g., Mia Pharaoh Outfit)**
>>> **Character Outfit Color (e.g., Mia Pharaoh - Red)**

# Blender Project

Before integrating your character model into the project, it needs to be animated for in-game use. We've developed a special Blender tool that streamlines this process, automating animation creation and export with a single click.

1. **Download Blender Tool**: Obtain the correct Blender version from the provided link in the releases section.
2. **Import Model and Assign Skinning**: Utilize Blender to import your model and set up skinning.

# Unity Project

### Creating a New Character Directory

1. **Navigate to Workshop Content Directory**: Access the Characters section and locate the '__Ctrl+D - New Character' directory.
2. **Duplicate Directory**: Select the directory and duplicate it by pressing Ctrl+D.
3. **Rename Directory**: Rename the duplicated directory with your desired character's name, which will categorize the character/outfit in the Main Menu.

![Character Directory](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/fa7d8e3c-843e-4e4b-8ec0-32ce0e29dbea)

![Character Directory Renaming](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/111d733c-8b88-4d17-b358-46424cae666c)

### Initializing Exported Animations

1. **Copy [Blender Exported Files](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/wiki/New-Characters-Character-Skins/_edit#blender-project) to project**: Move the files exported from Blender into the "__PUT_Blender_ANIM_Export_here" directory.
2. **Initialize Animations**: Select the 'Workshop Char Anim Config' file within the directory mentioned above and click 'Initialize From Directory' to set up all exported animations.

![Initializing Animations](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/1eba97cd-7a1d-446d-987a-ce047196b70c)

### Creating Outfit Directories

You can create multiple outfit directories for a single character.

1. **Duplicate '__Ctrl+D - New OUTFIT' Directory**: Duplicate this directory using Ctrl+D.
2. **Rename Directory**: Rename it with the desired outfit name, which will categorize the outfit in the Main Menu.
3. **Place 3D Model**: Insert the 3D model exported from Blender into the '3D Models' directory.

### Creating Color Directories for Outfits

For each outfit, you can have multiple color variations.

1. **Duplicate '__Ctrl+D - New COLOR' Directory**: Duplicate using Ctrl+D.
2. **Rename Directory**: Give it an appropriate name.

***
Next: [New Vehicles](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/wiki/New-Vehicles)
