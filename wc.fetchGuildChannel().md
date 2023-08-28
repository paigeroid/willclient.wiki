- Description: Fetches a guild's channel by ID or mention
<br>

## Parameters
- ID/Mention `String`: Channel ID or mention to fetch
- ?Guild `Guild`: Guild to fetch the user from (defaults to the guild it was used in)
<br>

## Setup
```js
await wc.fetchGuildChannel("Channel ID")

await wc.fetchGuildChannel("Channel ID", Guild)

await wc.fetchGuildChannel("<#Channel ID>")

await wc.fetchGuildChannel("<#Channel ID>", Guild)
```