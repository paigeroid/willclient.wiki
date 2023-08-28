Events work differently than Discord.JS because they have their own list of custom events such as button and select menu events<br><br>
For a full list of events go [here](https://github.com/paigeroid/willclient/blob/main/lists/eventList.js) or use wc.eventList

<br>

# Event Listening
Events while working differently are cross compatible with Discord.JS' client.on() function the only main difference is the fact that wc has custom events.<br><br>

In this example it logs the bot's username and ID
```js
// discord.js
client.on("ready", (ctx) => {
    console.log(`Logged in as @${ctx.user.username} (${ctx.user.id})`);
});

// willclient
wc.event("ready", (ctx) => {
    console.log(`Logged in as @${ctx.user.username} (${ctx.user.id})`);
});
```
Events can be used to do things like respond to buttons like in this example
```js
wc.event("buttonPress", (ctx) => {
    if (ctx.customId == "accept") {
        ctx.reply("Accepted!")
    }
});

// or

wc.buttonAction( (ctx) => {
    if (ctx.customId == "accept") {
        ctx.reply("Accepted!")
    }
});
```
<br>

# Event Related Functions
### wc.event()
- **Description:** creates a new event listener
- **Setup:** wc.event(name, function)
- **Aliases:** on, action
- **Parts:** [ctx](https://github.com/paigeroid/willclient/wiki/Events#event-listening)
<br>

### wc.eventList
- **Description:** Object with every custom event and it's Discord.JS version
- **Setup:** wc.eventList
- **Returns:** `Object`
<br>

### wc.buttonAction()
- **Description:** event listener specifically for buttons
- **Setup:** wc.buttonAction(function)
- **Parts:** [ctx](https://github.com/paigeroid/willclient/wiki/Events#event-listening)
<br>

### wc.selectionAction()
- **Description:** event listener specifically for selections
- **Setup:** wc.selectionAction(function)
- **Aliases:** selectMenuAction
- **Parts:** [ctx](https://github.com/paigeroid/willclient/wiki/Events#event-listening)
<br>

### wc.rowAction()
- **Description:** event listener specifically for action rows
- **Setup:** wc.rowAction(function)
- **Parts:** [ctx](https://github.com/paigeroid/willclient/wiki/Events#event-listening)
<br>