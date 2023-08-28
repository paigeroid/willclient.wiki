- Description: Fetches a guild user by ID
<br>

## Parameters
- ID `String`: User ID to fetch
- ?Guild `Guild`: Guild to fetch the user from (defaults to the guild it was used in)
<br>

## Setup
```js
wc.fetchGuildUser("User ID")

wc.fetchGuildMember("User ID")

wc.fetchGuildUser("User ID", Guild)

wc.fetchGuildMember("User ID", Guild)

wc.fetchGuildUser("<@User ID>")

wc.fetchGuildMember("<@User ID>")

wc.fetchGuildUser("<@User ID>", Guild)

wc.fetchGuildMember("<@User ID>", Guild)
```