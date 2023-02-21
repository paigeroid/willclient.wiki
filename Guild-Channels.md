<div align="center">
	<br />
	<img src="https://github.com/nuttmegg/discord.ps/blob/main/assets/documentation%20logo.png">
</div>

# Run Down
Discord.PS improves on how guild channels can be used in a few ways
<br><br>

# Channel Count
Discord.PS' channel count uses the guild's channel cache so it may not be accurate until you restart the bot
```js
PSClient.guild.channelCount(?guild);
```
<br>

# Channels
PSClient.guild.channels() returns a list of all channels only excluding categories (text, voice, and thread)<br>
Uses the guild's channel cache so it may not update until you restart the bot
```js
PSClient.guild.channels(?guild);
```
<br>

# Text Channels
PSClient.guild.textChannels() returns a list of only text channels<br>
Uses the guild's channel cache so it may not update until you restart the bot
```js
PSClient.guild.textChannels(?guild);

// or

PSClient.guild.TCs(?guild);
```
<br>

# Voice Channels
PSClient.guild.voiceChannels() returns a list of only voice channels<br>
Uses the guild's channel cache so it may not update until you restart the bot
```js
PSClient.guild.voiceChannels(?guild);

// or

PSClient.guild.VCs(?guild);
```
<br>

# Threads
PSClient.guild.threadChannels() returns a list of only thread channels<br>
Uses the guild's channel cache so it may not update until you restart the bot
```js
PSClient.guild.threadChannels(?guild);

// or

PSClient.guild.threads(?guild);
```
<br>

# Categories
PSClient.guild.categories() returns a list of only text channels<br>
Uses the guild's channel cache so it may not update until you restart the bot
```js
PSClient.guild.categories(?guild);
```
<br>

# Stuff
PSClient.guild.stuff() returns a list of all channels (category, text, voice, and thread)<br>
Uses the guild's channel cache so it may not update until you restart the bot
```js
PSClient.guild.stuff(?guild);
```
<br>

# ChannelF
ChannelF is a function that lets you use every channel in a server constantly updating although it's limited due to Discord.JS limitations<br>
```js
PSClient.guild.channelF( (channels) => {
	channels.forEach( (channel) => {
		console.log(channel.id);	
	});
});
```