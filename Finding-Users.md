<div align="center">
	<br />
	<img src="https://github.com/nuttmegg/discord.ps/blob/main/assets/documentation%20logo.png">
</div>

# Run Down
To do most things with voice you might have to use this to find users in a voice channel
<br><br>

# Finding Users
The call for finding voice users is PSClient.voice.find() and you use it like this:
```js
PSClient.voice.find(user, (channel) => {
	// do stuff
});
```
Finding users is essential for most voice related functions like join, leave, mute, unmute, deafen, undeafen, lock, unlock, lockUser, and unlockUser
```js
PSClient.voice.find(user, (channel) => {
	PSClient.voice.join(channel);
	console.log(`Joined ${channel.name}`);
});
```