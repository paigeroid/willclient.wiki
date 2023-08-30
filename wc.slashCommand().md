- Description: Creates a new slash command.
<br>

## Parameters
- Name `String`: The name of the command **(REQUIRED)**
- Description `String`: A description of the command **(REQUIRED)**
- Cooldown `String` or `Number`: Cooldown for the command, if number it defaults to seconds. ( 10 == "10s")
- Options `Array`: Options for the command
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
        name: String, // command name (required)
        description: String, // command description (required)
        options: Array, // command options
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

## Options
- Name `String`: Name of the option
- Description `String`: Description of the option
- Required `Boolean`: If the option is required or not
- Type `String` or `Number`: Type of the option
```js
{
    name: String,
    description: String,
    required: Boolean,
    type: String || Number
}
```
| Types             | Alternates                       | Bits |
|-------------------|----------------------------------|------|
| sub_command       | • sub_com <br> • sub             | 1    |
| sub_command_group | • sub_com_group <br> • sub_group | 2    |
| string            | • str                            | 3    |
| integer           | • int                            | 4    |
| booelan           | • bool                           | 5    |
| user              | • member                         | 6    |
| channel           | None                             | 7    |
| roles             | None                             | 8    |
| mentionable       | • mention                        | 9    |
| number            | • num                            | 10   |
| attachment        | • file                           | 11   |
<br>

## Setup
```js
await wc.slashCommand("name", "description", async (ctx, cmd) => {
    // action
})

await wc.slashCommand( {name: "name", description: "description"}, async (ctx, cmd) => {
    // action
})

await wc.slashCommand( {name: "name", desc: "description"}, async (ctx, cmd) => {
    // action
})

await wc.slashCommand( {name: "name", desc: "description", cooldown: 10}, async (ctx, cmd) => {
    // action
})

await wc.slashCommand( {name: "name", desc: "description", cooldown: "10s"}, async (ctx, cmd) => {
    // action
})
```
<br>

## Examples
!ping command
```js
async function action(ctx, cmd) {
	ctx.reply("pong!")
}

(async () => {
	await wc.slashCommand( name: "ping", desc: "Replies with pong!", action );	
})()
```
!say command
```js
let options = [{
    name: "text",
    desc: "What it sends",
    type: "string",
    required: true
}]

async function action(ctx, cmd) {
	ctx.channel.send(cmd.args[0].value)

	wc.reply(`Well said!`, { ephemeral: true })
}

(async () => {
	await wc.slashCommand({ name: "say", desc: "Sends what you enter", options: options}, action);
})()
```
!avatar command
```js
async function action(ctx, cmd) {
	let user = (cmd.args[0]) ? await wc.fetchUser(cmd.args[0].value) : ctx.user

	await ctx.reply(wc.user.avatar(user))
};

let options = [
	{
		name: "user",
		description: "user to get",
		type: "user"
	}
];

(async () => {
	await wc.slashCommand({ name: "avatar", desc: "Sends a user's avatar", options: options}, action);	
})()
```
!avatar command (with cooldown)
```js
async function action(ctx, cmd) {
	if (cmd.onCooldown) wc.reply("on cooldown!", { ephemeral: true });

	let user = (cmd.args[0]) ? await wc.fetchUser(cmd.args[0].value) : ctx.user

	await ctx.reply(wc.user.avatar(user))
};

let options = [
	{
		name: "user",
		description: "user to get",
		type: "user"
	}
];

(async () => {
	await wc.slashCommand({ name: "avatar", desc: "Sends a user's avatar", options: options, cooldown: "5s"}, action);	
})()
```