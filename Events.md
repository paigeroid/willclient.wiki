<div align="center">
	<br />
	<img src="https://github.com/nuttmegg/discord.ps/blob/main/assets/documentation%20logo.png">
</div>

# Run Down
Events in Discord.PS work differently than Discord.JS because they have their own list of custom events such as button and select menu events<br><br>
For a full list of events go [here](https://github.com/nuttmegg/discord.ps/blob/main/lists/eventList.txt)

<br>

# Event listening
Events while working differently are cross compatible with Discord.JS' Client.on() function the only main difference is the fact that Discord.PS has custom events.<br><br>

In this example it logs the bot's tag (user#6868) when the bot is run
```js
// discord.js
Client.on("ready", (ctx) => {
    console.log(`Logged in as ${ctx.user.tag}`);
});

// discord.ps
PSClient.event("ready", (ctx) => {
    console.log(`Logged in as ${ctx.user.tag}`);
});
```
Events can be used to do things like respond to buttons like in this example
```js
PSClient.event("buttonPress", (ctx) => {
    if (ctx.customId == "accept") {
        ctx.reply("Accepted!")
    }
});
```