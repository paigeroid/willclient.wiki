- Description: Fetches a user by ID or mention
<br>

## Parameters
- ID/Mention `String`: User ID or mention to fetch
<br>

## Setup
```js
await wc.fetchUser("User ID")

await wc.fetchMember("User ID")

await wc.fetchUser("<@User ID>")

await wc.fetchMember("<@User ID>")
```