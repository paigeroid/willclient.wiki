Cooldowns can either be from specific commands or global if you set a global cooldown
<br>

## Parts
- onCooldown `Boolean`: If the command is on cooldown or not for the user
- cooldownType `String`: Either "commandCooldown" if the cooldown is from a command or "globalCooldown" if the cooldown is global
- cooldown `Object`: Info about the cooldown
<br>

## Examples
command cooldown
```js
wc.command( {name: "ping", cooldown: "5s"}, async (ctx, cmd) => {
    if (cmd.onCooldown) {
        return ctx.reply(`You can use this command again in ${cmd.cooldown.relative}`);
    }
    
    ctx.reply("Ping! Command is not on cooldown!");
});
```
global cooldown
```js
wc.setCooldown("5s")
```