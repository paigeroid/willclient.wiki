- Description: Parses stickers and returns info about them
<br>

## Parameters
- Sticker `Sticker`: Sticker to parse
<br>

## Sticker Info
- Name `String`: Name of the sticker
- Description `String`: Description of the sticker
- ID `String`: ID of the sticker
- Animated `Boolean`: If the sticker is animated or not
- URL `String`: Image URL for the sticker
```js
{
    id: "StickerID",
    name: "StickerName",
    description: "StickerDescription",
    animated: true || false,
    url: "https://cdn.discordapp.com/stickers/StickerID.png"

}
```
<br>

## Setup
```js
wc.parseSticker(Sticker)
```