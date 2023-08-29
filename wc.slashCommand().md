- Description: Creates a new slash command.
<br>

## Parameters
- Name `String`: The name of the command 
- Description `String`: A description of the command
- Cooldown `String` or `Number`: Cooldown for the command, if number it defaults to seconds. ( 10 == "10s")
- Options ``: Options for the command
- Action `Function`: What is done when the command is ran
- NSFW `Boolean`: If the command is NSFW or not
<br>

## Parts
- ctx `Interaction`: Context of the command's interaction
- cmd `Command`: Info about the command like name, arguments, cooldown, etc
```js
{
    ctx: Interaction, // interaction for the command

    cmd: {
        name: String, // command name
        description: String, // command description
        options: // command options
        nsfw: Boolean, // if the command is nsfw or not
        args: Array, // command arguments
        data: Function, // action the command does

        cooldown: {
            data: Set, // stores the users on cooldown
            active: Boolean, // if the cooldown is active
            time: Number, // how long the cooldown is

            relative: String, // relative unix timestamp
            raw: Number, // raw unix timestamp

            handle: Function, // handler
            fetch: Function // fetcher
        },

        onCooldown: Boolean, // if the command is on cooldown
        cooldownType: String // type of cooldown
    }
}
```
<br>

## Setup
```js
wc.slashCommand("name", async (ctx, cmd) => {
    // action
})

wc.slashCommand( {name: "name"}, async (ctx, cmd) => {
    // action
})

wc.slashCommand( {name: "name", description: "description"}, async (ctx, cmd) => {
    // action
})

wc.slashCommand( {name: "name", cooldown: 10}, async (ctx, cmd) => {
    // action
})

wc.slashCommand( {name: "name", cooldown: "10s"}, async (ctx, cmd) => {
    // action
})
```
<br>

## Examples
!ping command
```js
wc.slashCommand("ping", async (ctx) => {
    ctx.reply("pong!");
});
```
!say command
```js
wc.command("say", async (ctx, cmd) => {
    console.log(cmd.args[0]); // "arguments"
    console.log(cmd.args[1]); // "are"
    console.log(cmd.args[cmd.args.length-1]); // "thing!"

    ctx.channel.send(cmd.args.join(" ")); // sends "arguments are a thing!"
});
```
!avatar command
```js
wc.slashCommand( {name: "avatar"}, async (ctx, cmd) => {
    // if there is no argument it defaults to the message author
    let user = await wc.fetchUser(cmd.args[0]);

    return ctx.reply(wc.user.avatar(user));
});
```
!avatar command (with cooldown)
```js
wc.command( {name: "avatar", cooldown: "3s"}, async (ctx, cmd) => {
    if (cmd.onCooldown) return wc.reply("Command is on cooldown!", { ephemeral: true });
    
    // if there is no argument it defaults to the message author
    let user = await wc.fetchUser(cmd.args[0]);

    return ctx.reply(wc.user.avatar(user));
});
```