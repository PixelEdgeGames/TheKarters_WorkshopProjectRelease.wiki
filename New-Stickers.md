Prev: [New Wheels](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/wiki/New-Wheels)
***

# Introduction

In this guide, you'll learn how to add Stickers to existing ones or create entirely new Stickers. The structured approach mirrors the game, where you choose a Sticker Type and then a Sticker Color Type for your modding project.

> **Sticker Type (e.g., Base Sticker)**
>> **Sticker Color (e.g., Base Sticker - Color Red)**

# Unity Project

### Creating a New Sticker Directory

1. **Navigate to Workshop Content Directory**: Go to the Stickers section and find the '__Ctrl+D - New Sticker' directory.
2. **Duplicate Directory**: Select the directory and duplicate it by pressing Ctrl+D.
3. **Rename Directory**: Rename the duplicated directory to your desired sticker's name, categorizing the sticker in the Main Menu.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/d40f873e-4ceb-4e9f-b9b7-f1ca5812d488)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/65e5c155-f898-4c49-8267-1b8ab41d13db)

### Creating Sticker & Variants

Sticker textures are straightforward to implement. Simply place your square texture inside the directory, and it's set. The parent sticker directory will group all sticker color variations inside.

Sticker properties such as color and size can be edited directly in the game, so sticker textures should serve more as sticker variations than sticker colors. For instance, you might have a sticker group called Graffiti, with color variations featuring different graffiti types, though you can also create simple color variations.

1. **Duplicate '__Ctrl+D - New COLOR' Directory**: Use Ctrl+D for duplication.
2. **Rename Directory**: Assign an appropriate name.
3. Insert a single Square sticker texture into the newly created directory.
4. Adjust the texture setting to 'Alpha is Transparency'. If the Apply button isn't visible, use the scrollbar on the right.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/79a11bad-b0b7-431a-9730-21bed4b0a906)

After adjusting the Alpha setting, the background will become transparent.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/73269ae8-e783-4d47-b3a9-e5516a1939af)

That's all there is to it - create more sticker variations for the parent group by repeating this process.
