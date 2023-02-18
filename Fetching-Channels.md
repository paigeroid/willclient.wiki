<div align="center">
	<br />
	<img src="https://github.com/nuttmegg/discord.ps/blob/main/assets/documentation%20logo.png">
</div>

# Run Down
Fetching channels is taking an id or a mention (#channel or <#id>) and returning the channel's info<br>
If the channel does not exist it returns null
<br><br>

# Fetching Cache Channels
Cache channel fetching is called with PSClient.fetchChannel() and it uses the bot's channel cache to return the channel's info<br>
It also has an optional guild value if you wish to use it and it defaults to ctx.guild
```js
let channel = PSClient.fetchChannel(channel);

// or for guild

let channel = PSClient.fetchChannel(channel, guild);
```
<br>

# Fetching Guild Channels
Guild channel fetching is called with PSClient.fetchGuildChannel() and it uses the guild to return the channel's info<br>
It as well has an optional guild value if you wish to use it and it also defaulting to ctx.guild
```js
let channel = await PSClient.fetchGuildChannel(channel);

// or for guild

let channel = await PSClient.fetchGuildChannel(channel, guild);
```

<br>

# Fetch Channel Related Functions
### PSClient.fetchChannel
- **Description:** Fetches the info for a channel using the bot's cache
- **Setup:** PSClient.fetchChannel(channel, ?guild)
- **Returns:** `Channel`
<br>

### PSClient.fetchGuildChannel
- **Description:** Fetches the info for a channel using the guild
- **Setup:** PSClient.fetchGuildChannel(channel, ?guild)
- **Returns:** `Guild Channel`
<br>