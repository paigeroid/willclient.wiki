- Description: Creates a new slash command listener.
<br>

## Parts
- ctx `Interaction`: Context of the command's interaction
- cmd `Command`: Info about the command like name, arguments, cooldown, etc
<br>

## Parameters
- Action `Function`: What it does when a button is pressed 
<br>

## Setup
```js
wc.commandAction( async (ctx, cmd) => {
    // action
})

wc.event( "command", async (ctx, cmd) => {
    // action
})

wc.event( "commandRan", async (ctx, cmd) => {
    // action
})
```
<br>

## Example
```js
wc.commandAction( async (ctx, cmd) => {
    if (cmd.name == "ping") {
        ctx.reply("Pong!")
    }
});
```