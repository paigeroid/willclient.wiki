<div align="center">
	<br />
	<img src="https://github.com/nuttmegg/discord.ps/blob/main/assets/documentation%20logo.png">
</div>

# Run Down
Fetching guilds is taking an id and returning the guild's info<br>
If the guild does not exist it returns null
<br><br>

# Fetching Guilds
Guild fetching is called with PSClient.fetchGuild() and it uses the bot's guild cache to return the guild's info
```js
let guild = PSClient.fetchGuild(guild);
```
<br>

# Fetch Guild Related Functions
### PSClient.fetchGuild
- **Description:** Fetches the info for a guild using the bot's cache
- **Setup:** PSClient.fetchGuild(guild)
- **Returns:** `Guild`
<br>