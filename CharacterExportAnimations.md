# Custom Characters - Exporting Animations
-----------------

This is the final step, requiring the use of only a single option to export all animations necessary for the game.

Press the "Export Animations" button located in the "Rig Tools" tab.

![obraz](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/79153211/ce9b1380-3b94-4cfa-bc62-35f4b8211628)

You will see the standard Blender export window. Choose a convenient location on your computer - a package with all your character files will be created there. But before you do that, let's discuss some additional settings available in the tab on the right.

![obraz](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/79153211/40ebd335-4f15-4621-9e6d-2ca2ad1347a7)

The default settings are universal, so you don't have to worry about them that much. If you leave them as they are, everything will work perfectly fine. However, if for some reason you need to change something, below is a description of each of the available options.

Basic Settings:
* **Character Name** - the name of your character entered here will be used in all files that will be generated during export.
* **Export Animations** - enabled by default, this option decides whether all animations will be exported along with your rigged character in separate *.fbx files or not. If you are creating additional versions of an already existing character (additional outfits, skins, variants), uncheck this option to export only one file with your character model, without exporting the entire animation set each time.

Advanced Settings:
* **Include Shape Keys** - if your character has animated facial expressions created using Shape Keys, this option must be enabled for the animation data to be exported correctly. If you don't want to export, or don't use shape keys at all, you can uncheck this option to minimally reduce the size of your exported files.
* **Include Character Model** - if you want your character model to be included in each of your animation files, you can enable this option. However, unless you have a compelling reason to do so, there is no need to enable this checbox. Including a character model in each animation file can significantly increase the size of your export, so only use this option if you absolutely need it.
* **Include Weapons Models** - specially modified animations of all items used in the game are exported along with your character. Similarly to the previous option, you can include their models in their animation files. This option will also increase the size of your export, so unless you are trying to make a more advanced mod, just leave it disabled.

![obraz](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/79153211/0f6181ef-7abe-42ee-afee-d65e62c9a788)

Once you have selected a convenient location on your hard drive, simply press the "Export Animation" button and wait a moment. Depending on your settings, the export of files may take a while. When the file generation is complete, a message will be displayed.

![obraz](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/79153211/fba11d1e-a779-4610-8460-304ea6dc0774)

