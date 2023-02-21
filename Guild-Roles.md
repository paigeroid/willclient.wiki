<div align="center">
	<br />
	<img src="https://github.com/nuttmegg/discord.ps/blob/main/assets/documentation%20logo.png">
</div>

# Run Down
Discord.PS improves on how guild roles can be used in a few ways
<br><br>

# Role Count
Discord.PS' role count uses the guild's role cache so it may not be accurate until you restart the bot
```js
PSClient.guild.roleCount(?guild);
```
<br>

# Roles
PSClient.guild.roles() returns a list of all roles<br>
Uses the guild's role cache so it may not update until you restart the bot
```js
PSClient.guild.roles(?guild);
```
<br>

# RoleF
RoleF is a function that lets you use every role in a server constantly updating although it's limited due to Discord.JS limitations<br>
```js
PSClient.guild.roleF( (roles) => {
	roles.forEach( (role) => {
		console.log(role.id);	
	});
});
```