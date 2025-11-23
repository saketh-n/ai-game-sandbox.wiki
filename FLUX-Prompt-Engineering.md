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
  "prompt": "2D sprite sheet of a pineapple superhero character with red cape and utility belt, pixel art style for platformer game. Four frames of walking animation cycle displayed side by side from left to right. Frame 1: neutral standing pose. Frame 2: left leg lifted mid-step. Frame 3: right leg lifted mid-step. Frame 4: both feet planted completing stride. Consistent character design across all frames with clear distinct poses. Clean white background, retro game sprite aesthetic, sharp pixel details, vibrant yellow pineapple body with green spiky leaves on top",
  "style": "pixel art sprite sheet, 2D platformer game graphics, retro gaming aesthetic",
  "additional_instructions": "Ensure perfect consistency in character design across all four frames. Each frame should show clear progression of walking cycle with distinct leg positions. Frames arranged horizontally in sequence. Clean separation between frames."
}
```