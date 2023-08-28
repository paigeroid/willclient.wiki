- Description: Fetches a guild user by ID or mention
<br>

## Parameters
- ID/Mention `String`: User ID or mention to fetch
- ?Guild `Guild`: Guild to fetch the user from (defaults to the guild it was used in)
<br>

## Setup
```js
await wc.fetchGuildUser("User ID")
await wc.fetchGuildMember("User ID")

await wc.fetchGuildUser("User ID", Guild)
await wc.fetchGuildMember("User ID", Guild)

await wc.fetchGuildUser("<@User ID>")
await wc.fetchGuildMember("<@User ID>")

await wc.fetchGuildUser("<@User ID>", Guild)
await wc.fetchGuildMember("<@User ID>", Guild)
```