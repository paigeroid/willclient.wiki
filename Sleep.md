<div align="center">
	<br />
	<img src="https://github.com/nuttmegg/discord.ps/blob/main/assets/documentation%20logo.png">
</div>

# Run Down
Sleep allows you to create short delays in your code either with seconds or milliseconds
<br><br>

# Sleep
Sleep sleeps for seconds<br>
The call for sleep is PSClient.sleep() and this is how it's setup:
```js
// async is required for it to work
PSClient.command( {name: "sleep"}, async (ctx, cmd) => {
    ctx.channel.send("This message is sent first then it'll wait for 3 seconds");

    await PSClient.sleep(3);

    ctx.channel.send("Then it'll send this one after the 3 seconds is up");
});
```
<br>

# SleepMs
SleepMs sleeps for milliseconds<br>
The call for sleepMs is PSClient.sleepMs() and this is how it's setup:
```js
// async is required for it to work
PSClient.command( {name: "sleepMs"}, async (ctx, cmd) => {
    ctx.channel.send("This message is sent first then it'll wait for 3 seconds");

    await PSClient.sleepMs(3000);

    ctx.channel.send("Then it'll send this one after the 3 seconds is up");
});
```