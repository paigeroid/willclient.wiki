<div align="center">
	<br />
	<img src="https://github.com/nuttmegg/discord.ps/blob/main/assets/documentation%20logo.png">
</div>

# Run Down
Discord.PS improves on how guild stickers can be used in a few ways
<br><br>

# Sticker Count
Discord.PS' sticker count uses the guild's sticker cache so it may not be accurate until you restart the bot
```js
PSClient.guild.stickerCount(?guild);
```
<br>

# Stickers
PSClient.guild.stickers() returns a list of all stickers<br>
Uses the guild's sticker cache so it may not update until you restart the bot
```js
PSClient.guild.stickers(?guild);
```
<br>

# StickerF
StickerF is a function that lets you use every sticker in a server constantly updating although it's limited due to Discord.JS limitations<br>
```js
PSClient.guild.stickerF( (stickers) => {
	stickers.forEach( (sticker) => {
		console.log(sticker.id);
	});
});
```