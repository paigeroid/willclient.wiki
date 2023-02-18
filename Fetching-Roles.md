<div align="center">
	<br />
	<img src="https://github.com/nuttmegg/discord.ps/blob/main/assets/documentation%20logo.png">
</div>

# Run Down
Fetching roles is taking an id or a mention (@role or <@&id>) and returning the role's info<br>
If the role does not exist it returns null
<br><br>

# Fetching Roles
Unfortunately roles can only be fetched with the guild<br>
Role fetching is called with PSClient.fetchRole() and it uses the guild to return the role's info<br>
It also has an optional guild value if you wish to use it and it defaults to ctx.guild
```js
let role = await PSClient.fetchRole(role);

// or for guild

let role = await PSClient.fetchRole(role, guild);
```
<br>

# Fetch Role Related Functions
### PSClient.fetchRole
- **Description:** Fetches the info for a role using the guild
- **Setup:** await PSClient.fetchRole(role, ?guild)
- **Aliases:** fetchGuildRole
- **Returns:** `Guild Role`
<br>