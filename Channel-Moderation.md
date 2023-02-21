<div align="center">
	<br />
	<img src="https://github.com/nuttmegg/discord.ps/blob/main/assets/documentation%20logo.png">
</div>

# Run Down
Discord.PS has built in channel moderation functions such as purge, lock, and unlock
<br><br>

# Purge
Purge is called with PSClient.channel.purge()<br>
If no channel is given it defaults to ctx.channel
```js
PSClient.channel.purge(amount, ?channel);
```
<br>

# Lock and Unlock
Lock is called with PSClient.channel.lock() and unlock is PSClient.channel.unlock()<br>
If no channel is given it defaults to ctx.channel
```js
PSClient.channel.lock(?channel);

PSClient.channel.unlock(?channel);
```