<div align="center">
	<br />
	<img src="https://github.com/nuttmegg/discord.ps/blob/main/assets/documentation%20logo.png">
</div>

# Run Down
Fetching users is taking an id (500714808912642048) or a mention (@user or <@500714808912642048>) and returning the user's info<br>
If the user does not exist it returns null
<br><br>

# Fetching Cache Users
Cache user fetching is called with PSClient.fetchUser() and it uses the bot's user cache to return the user's info<br>
It also has an optional guild value if you wish to use it and it defaults to ctx.guild
```js
let user = PSClient.fetchUser(user);

// or for guild

let user = PSClient.fetchUser(user, guild);
```
<br>

# Fetching Guild Users
Guild user fetching is called with PSClient.fetchGuildUser() and it uses the guild to return the user's info<br>
It as well has an optional guild value if you wish to use it and it also defaulting to ctx.guild
```js
let user = await PSClient.fetchGuildUser(user);

// or for guild

let user = await PSClient.fetchGuildUser(user, guild);
```
<br>

# Fetch User Related Functions
### PSClient.fetchUser
- **Description:** Fetches the info for a user using the bot's cache
- **Setup:** PSClient.fetchUser(user, ?guild)
- **Aliases:** fetchMember
- **Returns:** `User`
<br>

### PSClient.fetchGuildUser
- **Description:** Fetches the info for a user using the guild
- **Setup:** PSClient.fetchGuildUser(user, ?guild)
- **Aliases:** fetchGuildMember
- **Returns:** `Guild User`
<br>