<div align="center">
	<br />
	<img src="https://github.com/nuttmegg/discord.ps/blob/main/assets/documentation%20logo.png">
</div>

# Run Down
Commands are prefix commands that are stored in an array inside the PSClient they're a lot simpler to set up compared to Discord.JS and have a variety of features like cooldowns arguments etc
<br><br>

# Creating Commands
Commands have a pretty basic setup only requiring a name to be created although they have optional aliases and cooldowns.

In this example let's make a command called "ping" then tell it what to do when it's run<br>
Let's say that you made your prefix "!" if someone were to say "!ping" in chat the bot would reply with "pong!"
```js
PSClient.command( {name: "ping"}, (ctx) => {
	ctx.reply("pong!");
});
```
Now let's compare that to Discord.JS prefix commands:
```js
// discord.js
Client.on("messageCreate", (ctx) => {
	if (!ctx.content.startsWith(prefix) || ctx.content.endsWith(prefix) && ctx.content.startsWith(prefix)) return;

	if (ctx.content.split(" ")[0].toLowerCase() == `${prefix}ping`) {
		ctx.reply("pong!");
	}
});
```
(If you ever need it the way to access commands is through PSClient.commandList)
<br><br>

# Command Returns
When a command is run it returns ctx or context and cmd or command<br>
- ctx is the command's context including things like the author, guild, channel, etc
- cmd is the PSClient's command info such as name, aliases, arguments, cooldown, etc
<br>

# Using Arguments
Arguments are an array of things given after the command<br>
For this example let's make a !say command, if the message is "!say arguments are a thing!" you can use that in your command like this:
```js
PSClient.command( {name: "say"}, (ctx, cmd) => {
	console.log(cmd.args[0]); // "arguments"
	console.log(cmd.args[1]); // "are"
	console.log(cmd.args[cmd.args.length-1]); // "thing!"

	ctx.channel.send(cmd.args.join(" ")); // sends "arguments are a thing!"
});
```
<br>

# Adding Aliases
Aliases are alternate names for the commands<br>
For this example I'll use an avatar command with the aliases as ["av"] when someone says "!av" in chat it should run the command
```js
PSClient.command( {name: "avatar", aliases: ["av"]}, (ctx, cmd) => {
    // if there is no argument it defaults to the message author
    let user = PSClient.fetchUser(cmd.args[0]);

    return ctx.reply(PSClient.user.avatar(user));
});
```
<br>

# Adding Cooldowns
Cooldowns are the time that it takes for a user to use a command again mostly used for reducing spamming<br>
Let's take the last command and add a 1 second cooldown
```js
PSClient.command( {name: "avatar", aliases: ["av"], cooldown: "1s"}, (ctx, cmd) => {
    if (cmd.onCooldown) return PSClient.reply("Command is on cooldown!", {deleteAfter: "1s"});
    
    // if there is no argument it defaults to the message author
    let user = PSClient.fetchUser(cmd.args[0]);

    return ctx.reply(PSClient.user.avatar(user));
});
```
for more info on things like time you can check out the page on time [here](https://github.com/nuttmegg/discord.ps/wiki/Time)
<br><br>

# Command Related Functions
### PSClient.command
- **Description:** Used to create commands
- **Setup:** PSClient.command( {name, ?aliases, ?cooldown}, function )
- **Parts:** [ctx and cmd](https://github.com/nuttmegg/discord.ps/wiki/Commands#command-returns)
<br>

### PSClient.commandList
- **Description:** Array of created commands
- **Setup:** PSClient.commandList
- **Returns:** `Array`
<br>

### PSClient.commandExists
- **Description:** Checks if a command exists
- **Setup:** PSClient.commandExists(name)
- **Returns:** `Boolean`
<br>

### PSClient.fetchCommand
- **Description:** Fetches the info for a command
- **Setup:** PSClient.fetchCommand(name, ?func)
- **Aliases:** fetchCMD
- **Returns:** `Object/Function`
<br>

### PSClient.executeCommand
- **Description:** Used to execute commands manually
- **Setup:** PSClient.executeCommand(name, ctx, cmd)
- **Aliases:** executeCMD
- **Returns:** `Function`
<br>

### PSClient.commandFormat
- **Description:** Formats command messages (!command args) for use
- **Setup:** PSClient.commandFormat(string)
- **Returns:** `Object`
<br>

### PSClient.commandHandler
- **Description:** Handles PSClient commands
- **Setup:** PSClient.commandHandler(ctx)
- **Returns:** `None`
<br>