# Mod Tool
-----------------

We created special tool that will allow you to generate Mod Package and set all Mod information required for publication.

Open Mod Package Exporter via Pixel Tools

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/97437e6f-b1e1-4126-b7ba-e81e104a9b4c)

Tool should appear, where you can see an option to edit current mod or create new one.

# New Mod
-----------------

Press button to Create new Mod ( You ca create,edit, select and export multiple mods within the same project)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/2b90f980-7802-4cf0-ac08-6bee49471497)

# Mod Configuration
-----------------

Export Tool should appear. Below you can see example configuration of Mod and informations about each field

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/5d1a8b86-8f28-4ea0-8337-c9919865a4f1)

1. Mod Config File - Config used for this mod.
2. Mod Select - You can have multiple mods within single project. Here you can chose different mod for configuration and export.
3. Mod Delete/Create - here you can delete or create new mod
4. Mod ConfigID Name Hash - each item in the game (char,track,wheel,sticker etc.) have its own ConfigID. This configID need to be unique across the game and this Hash is used to generate unique config IDs for your items. ConfigID is used to display correct item in online races and replays so please do not change this ID after first mod upload.
5. Unique Update Key - Mods that you create are uploaded to Steam/Mods.IO and this name is used to find this mod so you can Update existing mod, instead of uploading new one every time. Do not change after initial mod upload to ensure you will be able to Update mod package.
6. Group Names Info - here you can read that the game uses directory names to group elements in game Main Menu. If you creating outfit or color variation for one of the game characters, then if you want your outfit to appear in correct character, then character directory name should have the name that the original game uses (original directories for game content are presented in other wiki page (please update). The same goes if someone would like to create outfit for your custom character and have this outfit grouped in Main Menu inside your character type.
7. Mod Name, Author, Tag, Visibility - select core information and configuration for mod
8. Mod Thumbnail and Screenshoots - png assets size need to be Under 1MB. Use "Show Thumbnail and Screens in Explorer" button to open pre-created png files directory, where you can edit them or replace with your own.
9. Override Screens - checkbox that will inform if we want to override ALL screens in Steam Mod Page. After initial mod upload you have an option to upload more than 4 screens so you may not want to replace current screenshoots available on Steam Mod Page with these 4 ones.
10. Override Description - similar to override screenshoots. During first mod upload you want to upload screenshots and description but not necesserly you want to replace current Mod page with this new informations (because you may edited it directly in Steam Page)
11. Set Mod version and changelog - it will be visible for players
12. (A & B & C) Select Mod Items for export - in 12b please select items that your mod will contain. If you don't see the directory for your item please refresh it using 12c button. You can see selected items for export in 12a item list
13. Mod Password - used to prevent other people from downloading your mod from the Steam and re-uploading this mod again as their own. Password file will be generated inside exported Mods directory. During upload this password file will be used for upload, but it won't be uploaded with the mod content, preventing others from uploading the mod again. If you want to share mod directory locally and keep the password safe, please remove password file from mod directory before sending to other players.
14. Export & Generate - Fast version will generate only thumbnails for items that are not yet created. Slow version will regenerate all thumbnails for items even if they are currently existing. When you are testing mod you dont want to generate new thumbnails for items each time - thats why fast mode button exist. If you changed model or material then you may want to regenerate thumbnails.

# Generate Mod
-----------------

When you press  Generate button, Mod package generation will begin. Tool will generate item thumbnails where required and pack all assets into packages along with thumbnail, screens and other elements.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/b00e11e8-fd54-4dde-adc6-13be90d2e682)

# Testing/Uploading Mod
-----------------

After successfull package generation, Directory Explorer will open with your Mod Directory

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/19e393d6-6ce3-4df0-8a91-fdef4f6e1464)

You can now copy this directory to the game 'Mods' directory (you can find it next to the game .exe path).

You can find game .exe path by selecting game in your Steam Library -> right mouse click->Properties->Installed Files->Browse

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/ef4b0d2d-04e9-4cec-940b-134491647b68)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/1f473bb2-1a1f-409b-948e-8912132b56c8)

It is best to remove previous Mod directory, but during development you should be able to replace it without any issues

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/f044ee72-d158-47aa-934b-75022221ddb4)

And that's all - after game launch your mod should be used by the game. You should be able to see your custom characters/vehicles/wheels in Preset Configuration Menu and your Custom Tracks in Tracks Selection screen.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/d69ee253-055f-4838-9deb-896d8e7b5e4d)

Local mods are loaded only on game launch. Steam mods can be subscribed anytime game is running.

Loaded mod can be replaced when game is running (thumbnails won't update but the package is always loaded as fresh that result with possibility of replacing and viewing updated character/vehicle/wheel/sticker model and to reload current custom track)

Mods that are inside local Mods directory are detected by in-game Mods Publish tool. You can share Mod directory with your friends without uploading it to Steam, make sure you remove password file in shared directory if you don't want to enable uploading this mod by others.

Go to next wiki page to see how you can publish your Mod to Steam :)




