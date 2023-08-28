Commands are stored inside the WC instance and they're a lot simpler to set up compared to Discord.JS and have a variety of features like cooldowns, arguments, aliases, etc
<br><br>

# Creating Prefix Commands
Prefix commands have a pretty basic setup only requiring a name to be created although they have optional aliases and cooldowns.

In this example let's make a prefix command called "ping" then tell it what to do when it's run<br>
Let's say that you made your prefix "!" if someone were to say "!ping" in chat the bot would reply with "pong!"
```js
wc.command("ping", (ctx) => {
	ctx.reply("pong!");
});
```
Now let's compare that to Discord.JS prefix commands:
```js
// discord.js
client.on("messageCreate", (ctx) => {
	if (!ctx.content.startsWith(prefix) || ctx.content.endsWith(prefix) && ctx.content.startsWith(prefix)) return;

	if (ctx.content.split(" ")[0].toLowerCase() == `${prefix}ping`) {
		ctx.reply("pong!");
	}
});
```
(If you ever need it the way to access commands is through wc.commandList)
<br><br>

# Command Returns
When a command is run it returns ctx (message context) and cmd (command info)<br>
- ctx is the context of the command's message/interaction including things like the author, guild, channel, etc
- cmd is the command's info such as name, aliases, arguments, cooldown, etc
<br>

# Using Arguments
Arguments are an array of things given after the command<br>
For this example let's make a !say command, if the message is "!say arguments are a thing!" you can use that in your command like this:
```js
wc.command("say", (ctx, cmd) => {
	console.log(cmd.args[0]); // "arguments"
	console.log(cmd.args[1]); // "are"
	console.log(cmd.args[cmd.args.length-1]); // "thing!"

	ctx.channel.send(cmd.args.join(" ")); // sends "arguments are a thing!"
});
```
<br>

# Adding Aliases (prefix only)
Aliases are alternate names for the commands<br>
For this example let's make an avatar command with the aliases as ["av"] when someone says "!av" in chat it should run the command
```js
wc.command( {name: "avatar", aliases: ["av"]}, (ctx, cmd) => {
    // if there is no argument it defaults to the message author
    let user = wc.fetchUser(cmd.args[0]);

    return ctx.reply(wc.user.avatar(user));
});
```
<br>

# Adding Cooldowns
Cooldowns are the time that it takes for a user to use a command again mostly used for reducing spamming<br>
Let's take the last command and add a 1 second cooldown
```js
wc.command( {name: "avatar", aliases: ["av"], cooldown: "1s"}, (ctx, cmd) => {
    if (cmd.onCooldown) return wc.reply("Command is on cooldown!", {deleteAfter: "1s"});
    
    // if there is no argument it defaults to the message author
    let user = wc.fetchUser(cmd.args[0]);

    return ctx.reply(wc.user.avatar(user));
});
```
for more info on things like time you can check out the page on time [here](https://github.com/paigeroid/willclient/wiki/Time)
<br><br>

# Command Related Functions
### wc.command()
- **Description:** Used to create commands
- **Setup:** wc.command( {name, ?aliases, ?cooldown}, function )
- **Parts:** [ctx and cmd](https://github.com/paigeroid/willclient/wiki/Commands#command-returns)
<br>

### wc.commandList
- **Description:** Array of created commands
- **Setup:** wc.commandList
- **Returns:** `Stew`
<br>

### wc.commandExists()
- **Description:** Checks if a command exists
- **Setup:** wc.commandExists(name)
- **Returns:** `Boolean`
<br>

### wc.fetchCommand()
- **Description:** Fetches the info for a command
- **Setup:** wc.fetchCommand(name, ?func)
- **Aliases:** fetchCMD
- **Returns:** `Object/Function`
<br>

### wc.executeCommand()
- **Description:** Used to execute commands manually
- **Setup:** wc.executeCommand(name, ctx, cmd)
- **Aliases:** executeCMD
- **Returns:** `Function`
<br>

### wc.commandFormat()
- **Description:** Formats command messages (!command args) for use
- **Setup:** wc.commandFormat(string)
- **Returns:** `Object`
<br>

### wc.commandHandler()
- **Description:** Handles willclient commands
- **Setup:** wc.commandHandler(ctx)
- **Returns:** `None`
<br>