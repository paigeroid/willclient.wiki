<div align="center">
	<br />
	<img src="https://github.com/nuttmegg/discord.ps/blob/main/assets/documentation%20logo.png">
</div>

# Run Down
Discord.PS improves on how guild emojis can be used in a few ways
<br><br>

# Emoji Count
Discord.PS' emoji count uses the guild's emoji cache so it may not be accurate until you restart the bot
```js
PSClient.guild.emojiCount(?guild);
```
<br>

# Emojis
PSClient.guild.emojis() returns a list of all emojis<br>
Uses the guild's emoji cache so it may not update until you restart the bot
```js
PSClient.guild.emojis(?guild);
```
<br>

# EmojiF
EmojiF is a function that lets you use every emoji in a server constantly updating although it's limited due to Discord.JS limitations<br>
```js
PSClient.guild.emojiF( (emojis) => {
	emojis.forEach( (emoji) => {
		console.log(emoji.id);	
	});
});
```