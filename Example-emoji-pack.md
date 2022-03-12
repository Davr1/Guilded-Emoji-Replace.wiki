# Example CSS

```css
:root {
    --sheet_emoji_size: 8;
    --sheet_emoji_padding: 1;
    --sheet_grid: 4; 
    --sheet: url('https://example.com/emojis/emojisheet.png');
}
.ReactionIcon-image[src="https://img.guildedcdn.com/asset/Emojis/grinning.webp"] { --img: url('https://example.com/emojis/1.png'); --x: 0; --y: 0; }
.ReactionIcon-image[src="https://img.guildedcdn.com/asset/Emojis/smiley.webp"] { --img: url('https://example.com/emojis/2.png'); --x: 1; --y: 0; }
.ReactionIcon-image[src="https://img.guildedcdn.com/asset/Emojis/smile.webp"] { --img: url('https://example.com/emojis/3.png'); --x: 2; --y: 0; }
.ReactionIcon-image[src="https://img.guildedcdn.com/asset/Emojis/grin.webp"] { --img: url('https://example.com/emojis/4.png'); --x: 3; --y: 0; }
.ReactionIcon-image[src="https://img.guildedcdn.com/asset/Emojis/laughing.webp"] { --img: url('https://example.com/emojis/5.png'); --x: 0; --y: 1; }
...
```

## :root
- `--sheet_emoji_size` is the size of each emoji in the grid. It doesn't matter if the size is exact (128 -> 128px) or relative (32 -> 128px), as long as the sheet_emoji_size:sheet_emoji_padding ratio doesn't change.
- `--sheet_emoji_padding` is the padding or border around emojis. I do not recommend using 0, as the colors of neighboring emojis could blend together.
- `--sheet_grid` is amount of rows and columns in the grid (Assuming that the grid is a square). If no --sheet is defined, sheet_grid can be set to 1.
- `--sheet` is the image used for the grid

<img src="https://gist.githubusercontent.com/Davr1/740941dfc98b18b4a8fafca03abdddaa/raw/example.svg" width="50%">

## ReactionIcon-image
.ReactionIcon-image is the Guilded emoji class. The [src="..."] selector selects the exact emoji based on the image source.
- `--img` is the new image (either bitmap or vector) that replaces the old one. If no --sheet is defined, it will fallback to --img.
- `--x` is the horizontal position of the emoji, in range 0 to sheet_grid-1. If --x is set to -1 (default), the original image will stay visible
- `--y` is the vertical position of the emoji, in range 0 to sheet_grid-1.

# Creating an emoji pack programatically

## Getting the emoji codes
For this, you will need to use an external dataset, as the Guilded source code ([guilded.gg/5aac053c/StockReactions.js](https://www.guilded.gg/5aac053c/StockReactions.js)) does not include codepoints. I recommend [iamcal/emoji-data/master/emoji.json](https://raw.githubusercontent.com/iamcal/emoji-data/master/emoji.json) and [Discord's source](https://canary.discord.com/assets/4187d3dd602e48db3f88.js). These two should cover most of the emojis names and codepoints, if not, try replacing strings such as "female" for "woman", "male" for "man", "--skin-tone" for " tone", "-" for " ", "_" for " ".\
Here's a modified json with additional data which I made for this project: [gist.githubusercontent.com/Davr1/239d0fe737bdb50fc84750c33a3d1d22/raw/emojis.json](https://gist.githubusercontent.com/Davr1/239d0fe737bdb50fc84750c33a3d1d22/raw/emojis.json)

## Generating an emoji sheet
This section is not yet finished.