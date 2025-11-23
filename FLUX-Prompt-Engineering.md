## Clearly identify images
* Image 1 and Image 2 vs Right or Left
* Or describe aspects that uniquely identify the image

## Be very literal with the prompts
* Specify clearly and precisely what changes you want made

## Use larger images (larger images = more tokens for context to the model)

## Walking prompt
Here is the prompt that gets the `pineapple character` to actually walk from a single image 

```
Show the character within the image walking where they start at neutral within the first frame and than lift up the left leg, than the right leg like they're walking. Make four distinct walking movements in each frame. Showcase each frame side by side from left to right
```

## All in one Generation
Its actually possible to prompt Flux 2 with JSON to get a single character sheet that contains a character walking
```
{
  "prompt": "2D sprite sheet of a dog character wearing a space suit with helmet and oxygen tank, pixel art style for platformer game. Eight frames of walking animation cycle displayed side by side from left to right. Frame 1: neutral standing pose. Frame 2: left front leg lifting. Frame 3: left front leg fully lifted mid-step. Frame 4: left front leg descending, right front leg preparing. Frame 5: both front legs planted transition. Frame 6: right front leg lifting. Frame 7: right front leg fully lifted mid-step. Frame 8: right front leg descending, completing full walk cycle. Consistent character design across all frames with clear distinct poses. Clean white background, retro game sprite aesthetic, sharp pixel details, white and orange space suit with transparent helmet showing dog face, visible oxygen tank on back",
  "style": "pixel art sprite sheet, 2D platformer game graphics, retro gaming aesthetic",
  "additional_instructions": "Ensure perfect consistency in character design across all eight frames. Each frame should show clear progression of complete walking cycle with distinct leg positions and subtle space suit details. Frames arranged horizontally in sequence. Clean separation between frames. Wide horizontal composition to fit all 8 frames."
}
```