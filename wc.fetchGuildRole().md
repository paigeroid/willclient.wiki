- Description: Fetches a guild role by ID
<br>

## Parameters
- ID `String`: Role ID or mention to fetch
- ?Guild `Guild`: Guild to fetch the user from (defaults to the guild it was used in)
<br>

## Setup
```js
wc.fetchGuildChannel("Role ID")

wc.fetchGuildChannel("<@&Role ID>")

wc.fetchGuildChannel("Role ID", Guild)

wc.fetchGuildChannel("<@&Role ID>", Guild)
```