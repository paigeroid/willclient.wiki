- Description: Creates a new selection listener.
<br>

## Parts
- ctx `Event`: Context of the selection event
<br>

## Parameters
- Action `Function`: What it does when a selection is submitted 
<br>

## Setup
```js
wc.selectionAction( async (ctx) => {
    // action
})
```
<br>

## Example
quiz
```js
wc.selectionAction( async (ctx) => {
    if (ctx.customId == "question") {
        if (ctx.values[0] == "a") {
            ctx.reply("You picked Option A!");
        }
        if (ctx.values[0] == "b") {
            ctx.reply("You picked Option B!");
        }
        if (ctx.values[0] == "c") {
            ctx.reply("You picked Option C!");
        }
        if (ctx.values[0] == "d") {
            ctx.reply("You picked Option D!");
        }
    }
});
```