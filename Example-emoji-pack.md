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
First, the :root selector defines properties about the emoji sheet:
- `--sheet_emoji_size` is the size of each emoji in the grid. It doesn't matter if the size is exact (128 -> 128px) or relative (32 -> 128px), as long as the sheet_emoji_size:sheet_emoji_padding ratio doesn't change.
- `--sheet_emoji_padding` is the padding or border around emojis. I do not recommend using 0, as the colors of neighboring emojis could blend together.
- `--sheet_grid` is amount of rows and columns in the grid. (Assuming that the grid is a square)
- `--sheet` is the image used for the grid
<img src="https://gist.githubusercontent.com/Davr1/740941dfc98b18b4a8fafca03abdddaa/raw/example.svg" width="50%">