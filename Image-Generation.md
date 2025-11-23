# Overview
The following is exploring image generation via the new FAL model, the goal of this is to come up with prompts that achieve the following: 


# Image Generation Topics 
## Characters
characters are generated with a white background and are showcased. The goal here is to generate multiple types of characters in various styles and to add make sure they can be consistently generated in a way thats usable

## Backgrounds
Backgrounds are generated and are well formed and rendered, the backgrounds encapsulate the world that the players will be playing in. What the exploration uncovers here is how many different styles can be generated and what are the optimal prompts

### Prompt Template

Here's the updated prompt instruction:
```
# Prompt instruction
Focus on being specific about how the level looks like and give the image generator plenty of instruction around what to display. Focus on difficulty and how this will impact the platforms showcased. Be sure to be specific about dimensions, and use exact terms. 

**Important constraints:**
- The image should contain ONLY the background environment and platforms - no characters, players, enemies, or NPCs should be visible in the scene
- All platforms must be static and fixed in their final state - the game engine does not support dynamic resizing, transformation, or visual effects on platforms during gameplay
- Avoid specifying animated platform effects, growing/shrinking platforms, or any platform state changes (such as "crumbling" or "flickering" platforms that change appearance)
- Visual indicators like cracks, wear, or damage patterns can be included for aesthetic purposes, but all platforms must remain fully solid and unchanged throughout gameplay
- Any difficulty-related platform characteristics (size, spacing, positioning) should be conveyed through static geometric properties only

example prompt template, output your response in a similar style: 
```
{
  "theme" : "Space Adventure", 
  "scene" : "Generate a 2d platformer background",
  "style" : "2d platformer",
  "difficulty" : "An easy platformer with wide platforms close together but with several gaps",
  "level design" : "Showcase varying platforms that alternate different levels of height throughout the scene going left to right"
}
```

```
Example image: 
<img width="1024" height="768" alt="image" src="https://github.com/user-attachments/assets/4d6c9d0d-8383-4a68-aa63-eeefda0f2da9" />

## Items
Can items be generated and be consistent? The goal here is to generate items and see how well generated they are in various styles. 

### Item prompt

```  
Create a sprite sheet of collectabale items in the style of an 8-bit retro video game with a white background
```

# Test images

## Character
<img width="1024" height="1024" alt="generated_1" src="https://github.com/user-attachments/assets/f26748fd-c0aa-4431-9601-72dc71d0b883" />

## Sprite sheet
<img width="623" height="814" alt="sprite_sheet" src="https://github.com/user-attachments/assets/c0a44944-d574-41cc-b85b-874fe80a175c" />

<img width="1024" height="768" alt="Alpha Image 232 (2)" src="https://github.com/user-attachments/assets/397985f6-d680-4d4b-8ae1-8250e0d84d73" />


## All in one Generation
Its actually possible to prompt Flux 2 with JSON to get a single character sheet that contains a character walking
```
{
  "prompt": "2D sprite sheet of a dog character wearing a space suit with helmet and oxygen tank, pixel art style for platformer game. Eight frames of walking animation cycle displayed side by side from left to right. Frame 1: neutral standing pose. Frame 2: left front leg lifting. Frame 3: left front leg fully lifted mid-step. Frame 4: left front leg descending, right front leg preparing. Frame 5: both front legs planted transition. Frame 6: right front leg lifting. Frame 7: right front leg fully lifted mid-step. Frame 8: right front leg descending, completing full walk cycle. Consistent character design across all frames with clear distinct poses. Clean white background, retro game sprite aesthetic, sharp pixel details, white and orange space suit with transparent helmet showing dog face, visible oxygen tank on back",
  "style": "pixel art sprite sheet, 2D platformer game graphics, retro gaming aesthetic",
  "additional_instructions": "Ensure perfect consistency in character design across all eight frames. Each frame should show clear progression of complete walking cycle with distinct leg positions and subtle space suit details. Frames arranged horizontally in sequence. Clean separation between frames. Wide horizontal composition to fit all 8 frames."
}
```
