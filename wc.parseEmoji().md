- Description: Parses emojis and returns info about them
<br>

## Parameters
- Emoji `String`: Raw emoji to parse
<br>

## Emoji Info
- Name `String`: Name of the emoji
- ID `String`: ID of the emoji
- Animated `Boolean`: If the emoji is animated or not
- URL `String`: Image URL for the emoji (gif if animated png if not)
```js
{
    name: "EmojiName",
    id: "EmojiID",
    animated: true || false,
    url: "https://cdn.discordapp.com/emojis/EmojiID.png"

}
```
<br>

## Setup
```js
wc.parseEmoji("<:EmojiName:EmojiID>") // normal

wc.parseEmoji("<a:EmojiName:EmojiID>") // animated
```