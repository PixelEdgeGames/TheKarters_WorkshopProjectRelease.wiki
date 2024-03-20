Prev: [Project Structure & Tools](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/wiki/Project-Structure)_
***

# Introduction

You can add new skins to existing characters or create completely new characters as well. 

Inside game first you select Character Type (for example Mia Character), after that you will select Character Outfit ( Mia Phraoph Outfit) and finally you can select Character Outfit Color ( Mia Phraoph Outfit - Red ). This structure is also used in modding project.

 > Character Type (Mia Character)
>>Character Outfit (Mia Pharaoph)
>>>Character Outfit Color (Mia Pharaoph - Red)

# Blender Project

Before importing your character model into project, we need to animate your character to be used inside the game. We developed special blender tool that will automate this process and export all required animation with a click of the button.

First Download Blender tool from releases:
Donload correct Blender version from this link:

Import your model and assign skinning

# Unity Project

### Creating new character directory
1. Navigate to Workshop Content Directory / Characters and select directory called '__Ctrl+D - New Character'
2. Select Directory and press Cltr+D to duplicate the directory
3. Rename Directory with your target character name. This name is used to categorize character/outfit in Main Menu
![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/fa7d8e3c-843e-4e4b-8ec0-32ce0e29dbea)
![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/111d733c-8b88-4d17-b358-46424cae666c)

### Initializing exported animations
1. Copy Blender exported files inside "__PUT_Blender_ANIM_Export_here" directory
2. Select 'Workshop Char Anim Config' file inside above directory and press 'Initialize From Directory' to initialize all exported animations
![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/1eba97cd-7a1d-446d-987a-ce047196b70c)

### Creating Outfit Directory - you can create multiple outfits directories for multiple outfits
1. Duplicate '__Ctrl+D - New OUTFIT' directory using Ctrl+D key 
2. Rename directory with your target outfit name. This outfit name will be used to categorize outfit in Main Menu
3. Put 3D model exported from Blender inside '3D Models' directory

### Creating Color directory for outfit - you can have multiple color variations for single outfit
1. Duplicate '__Ctrl+D - New COLOR' directory using Ctrl+D key
2. Rename directory

***
Next: [Project Structure & Tools](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/wiki/Project-Structure)_
