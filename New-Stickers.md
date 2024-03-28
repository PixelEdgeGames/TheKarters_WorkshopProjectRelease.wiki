Prev: [New Wheels](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/wiki/New-Wheels)
***

# Introduction

In this guide, you'll learn how to add Stickers to existing ones or create entirely new Stickers. Just like in the game, where you choose a Sticker Type and then a Sticker Color Type, this structured approach is mirrored in your modding project.

> **Sticker Type (e.g., Base Sticker)**
>> **Sticker Color (e.g., Base Sticker - Color Red)**

# Unity Project

### Creating a New Sticker Directory

1. **Navigate to Workshop Content Directory**: Access the Stickers section and locate the '__Ctrl+D - New Sticker' directory.
2. **Duplicate Directory**: Select the directory and duplicate it by pressing Ctrl+D.
3. **Rename Directory**: Rename the duplicated directory with your desired sticker's name, which will categorize the sticker in the Main Menu.

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/d40f873e-4ceb-4e9f-b9b7-f1ca5812d488)

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/65e5c155-f898-4c49-8267-1b8ab41d13db)

### Creating Sticker & Variants

Sticker textures are not requiring any steps to make them work. You just put your square texture inside and that is all. Parent sticker directory will group all sticker color variations inside.

You can edit sticker color, size and other properties directly in the game, so these sticker textures should be more like sticker variations rather than sticker colors. For example you may have sticker group called Graffiti and in color variations you may have different graffity types, but of course you can still create just simple color variations.

1. **Duplicate '__Ctrl+D - New COLOR' Directory**: Duplicate using Ctrl+D.
2. **Rename Directory**: Give it an appropriate name.
3. Put single Square sticker texture in this newly created directory.
4. Change texture setting to 'Alpha is Transparency'. If you dont see Apply button, then use scrollbar on right

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/79a11bad-b0b7-431a-9730-21bed4b0a906)

After Alpha setting you will abckground will be transparent

![image](https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/assets/48760094/73269ae8-e783-4d47-b3a9-e5516a1939af)


And that is all - create more sticker variations for parent group by repeating this process