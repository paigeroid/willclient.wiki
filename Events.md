<div align="center">
	<br />
	<img src="https://github.com/nuttmegg/discord.ps/blob/main/assets/documentation%20logo.png">
</div>

# Run Down
Events in Discord.PS work differently than Discord.JS because they have their own list of custom events such as button and select menu events<br><br>
For a full list of events go [here](https://github.com/nuttmegg/discord.ps/blob/main/lists/eventList.txt)

<br>

# Event Listening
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
<br>

# Event Related Functions
### PSClient.event
- **Description:** creates a new event listener
- **Setup:** PSClient.event(name, function)
- **Aliases:** on, action
- **Parts:** [ctx](https://github.com/nuttmegg/discord.ps/wiki/Events#event-listening)
<br>

### PSClient.eventList
- **Description:** Object with every event and it's Discord.JS version
- **Setup:** PSClient.eventList
- **Returns:** `Object`
<br>

### PSClient.buttonAction
- **Description:** event listener specifically for buttons
- **Setup:** PSClient.buttonAction(function)
- **Parts:** [ctx](https://github.com/nuttmegg/discord.ps/wiki/Events#event-listening)
<br>

### PSClient.selectionAction
- **Description:** event listener specifically for selections
- **Setup:** PSClient.selectionAction(function)
- **Aliases:** selectMenuAction
- **Parts:** [ctx](https://github.com/nuttmegg/discord.ps/wiki/Events#event-listening)
<br>

### PSClient.rowAction
- **Description:** event listener specifically for action rows
- **Setup:** PSClient.rowAction(function)
- **Parts:** [ctx](https://github.com/nuttmegg/discord.ps/wiki/Events#event-listening)
<br>