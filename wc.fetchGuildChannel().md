- Description: Fetches a guild's channel by ID
<br>

## Parameters
- ID `String`: Channel ID to fetch
- ?Guild `Guild`: Guild to fetch the user from (defaults to the guild it was used in)
<br>

## Setup
```js
wc.fetchGuildChannel("Channel ID")

wc.fetchGuildChannel("Channel ID", Guild)
```