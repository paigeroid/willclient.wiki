<div align="center">
	<br />
	<img src="https://github.com/nuttmegg/discord.ps/blob/main/assets/documentation%20logo.png">
</div>

# Run Down
Discord.PS has a simpler way to get avatar urls
<br><br>

# Avatar
To get a user's avatar with Discord.PS you can use PSClient.user.avatar()<br>
User defaults to ctx.author and dynamic defaults to false
```js
PSClient.user.avatar(?user, ?dynamic);
```