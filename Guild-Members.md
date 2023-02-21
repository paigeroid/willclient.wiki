<div align="center">
	<br />
	<img src="https://github.com/nuttmegg/discord.ps/blob/main/assets/documentation%20logo.png">
</div>

# Run Down
Discord.PS improves on how guild members can be used in a few ways although not as heavily as other guild pages<br>
**THERE ISN'T A NORMAL PSCLIENT.GUILD.MEMBERS OR A PSCLIENT.GUILD.MEMBERF DUE TO UNRELIANCE FROM DISCORD.JS SORRY**
<br><br>

# Member Count
Discord.PS' member count is the same as Discord.JS
```js
PSClient.guild.memberCount(?guild);
```
<br>

# Members
Members is a function that lets you use every member in a server although it's limited due to Discord.JS limitations<br>
The PSClient.guild.members() function is an F function if you've seen the other pages
```js
PSClient.guild.members( (members) => {
	members.forEach( (member) => {
		console.log(member.id);	
	});
});
```