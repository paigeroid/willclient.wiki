- Description: Creates a new prefix command.
<br>

## Parts
- ctx `Message`: Context of the command's message
- cmd `Command`: Info about the command like name, arguments, cooldown, etc
<br>

## Parameters
- Name `String`: The name of the command 
- Aliases `Array`: Array of alternate names for the command
- Cooldown `String` or `Number`: Cooldown for the command, if number it defaults to seconds. ( 10 == "10s")
<br>

## Setup
```js
wc.command("name", (ctx, cmd) => {
    // action
})

wc.command( {name: "name"}, (ctx, cmd) => {
    // action
})

wc.command( {name: "name", aliases: ["name2", "name3"]}, (ctx, cmd) => {
    // action
})

wc.command( {name: "name", cooldown: 10}, (ctx, cmd) => {
    // action
})

wc.command( {name: "name", cooldown: "10s"}, (ctx, cmd) => {
    // action
})
```