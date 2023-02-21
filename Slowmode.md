<div align="center">
	<br />
	<img src="https://github.com/nuttmegg/discord.ps/blob/main/assets/documentation%20logo.png">
</div>

# Run Down
Discord.PS has built in slowmode support
<br><br>

# Setting Slowmode
The way to set slowmode is PSClient.channel.setSlowmode()<br>
If no channel is given it defaults to ctx.channel
```js
PSClient.channel.setSlowmode(time, ?channel);
```
<br>

# Removing Slowmode
The way to remove a slowmode is PSClient.channel.removeSlowmode() or you can just set the slowmode to 0<br>
If no channel is given it defaults to ctx.channel
```js
PSClient.channel.removeSlowmode(?channel)
```
