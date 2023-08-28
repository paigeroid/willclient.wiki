- Description: Creates a new prefix command.
<br>

- Name `String`: The name of the command 
- Aliases `Array`: Array of alternate names for the command
- Cooldown `String` or `Number`: Cooldown for the command, if number it defaults to seconds. ( 10 == "10s")
<br>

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