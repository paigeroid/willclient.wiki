- Description: Creates a new event listener.
<br>

## Parts
- ctx `Event`: Context of the event
<br>

## Parameters
- Event `String`: The name of the event (for a full list go [here](https://github.com/paigeroid/willclient/blob/main/lists/eventList.js))
- Action `Function`: What it does when the event occurs 
<br>

## Setup
```js
wc.event("event", async (ctx) => {
    // action
})
```
<br>

## Examples
discord.js comparison
```js
// discord.js
client.on("ready", async (ctx) => {
    console.log(`Logged in as @${ctx.user.username} (${ctx.user.id})`);
});

// willclient
wc.event("ready", async (ctx) => {
    console.log(`Logged in as @${ctx.user.username} (${ctx.user.id})`);
});
```
welcome message
```js
wc.event("join", async (ctx) => {
    let channel = await wc.fetchChannel("welcome channel ID")

    channel.send(`Welcome ${ctx.user}!`)
})
```
button press
```js
wc.event("buttonPress", async (ctx) => {
    if (ctx.customId == "accept") {
        ctx.reply("Accepted!")
    }
});
```