# Creating Duo Character Mod (Step by Step)
---

If you are new to modding - please follow documentation and **create solo char mod first so you will get used to the workflow** 

This page is only about differences between solo/duo character mod setup. 

Please follow the solo character documentation to get step by step info.

🔗 https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/wiki/New-Characters-Character-Skins

---

# 🧪 How to Set Up Duo Characters in Unity Modding Project
## To make duo characters work, the workflow is almost the same as for a single one.  

In the latest Blender Tool version you have an option to
* export character as SOLO format ( default single-character mod)
* export as DUO - Character A (driver)
* export as DUO - Character B (supporter)

`Newest Blender tool has an option to import old blender character rig, so you can make your old character mods as DUOs without much effort!`

After exporting your character from Blender tool, follow these steps to setup and generate DUO character mod.

If something is not clear, just follow the solo character mod ducumentation 

🔗 https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/wiki/New-Characters-Character-Skins

---

### 📁 **Step 1: Duplicate Character Folder**  
Just start by duplicating the folder to create a new one for the DUO character MOD.

![Image](https://app.milanote.com/media/p/images/1U8g7g1Kp6iqbr/5s5/image.png)

---

### 🎞️ **Step 2: Add Blender Animations**  
Take the animation directories from the Blender tool export and copy them into the new character’s __PUT_Blender_ANIM_Export_here folder.

![Image](https://app.milanote.com/media/p/images/1U8g7S1Kp6iqbt/hHB/image.png)  
![Image](https://app.milanote.com/media/p/images/1U8g8k1Kp6iqbu/xo0/image.png?w=800)

Repeat this for the second character—just paste them into the same folder.  
You won't experience any conflicts: each animation file is named with `_A` or `_B`.

![Image](https://app.milanote.com/media/p/images/1U8g9p1Kp6iqbw/Rkb/image.png)

---

### ⚙️ **Step 3: Initialize Animations**  
Once imported, initialize all animations.

![Image](https://app.milanote.com/media/p/images/1U8gal1Kp6iqby/hsj/image.png)

You should now see everything properly initialized 👇

![Image](https://app.milanote.com/media/p/images/1U8gaV1Kp6iqbA/pxS/image.png)

---

### 📦 **Step 4: Import Models**  
Drag both models from the Blender export into the `3D Models` directory—same process as with a single character.

![Image](https://app.milanote.com/media/p/images/1U8geG1Kp6iqbC/R7P/image.png)

---

### 🧩 **Step 5: Drop Models into CharacterOutfitCore**  
Now drop both into `CharacterOutfitCore` as described in the solo character documentation.  
Tip: move the “B” character to the side—this helps later with assigning materials.

![Image](https://app.milanote.com/media/p/images/1U8gzI1Kp6iqbE/wiy/image.png?w=800)

From now on follow solo character documentation.

🔗 https://github.com/PixelEdgeGames/TheKarters_WorkshopProjectRelease/wiki/New-Characters-Character-Skins

---

### 🧪 **Step 6: Test in Game**  
After following the same final steps from the documentation, you’ll have a duo character setup with color variants. Time to test it in-game!

![Image](https://app.milanote.com/media/p/images/1U8gGq1Kp6iqbG/xnO/image.png?w=800)

---

### 🏷️ **Final Step: Tag Before Export**  
Before exporting, make sure to set a new tag:  
**Duo Characters!**

![Image](https://app.milanote.com/media/p/images/1U8gMt1Kp6iqbI/riH/image.png)

and make epic thumbnail!
![image](https://github.com/user-attachments/assets/7af87e8a-7116-4423-809d-3be908d47239)

---
