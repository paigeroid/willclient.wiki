- Description: Fetches a message by ID and channel
<br>

## Parameters
- ID `String`: Message ID to fetch
- ?Channel `Channel`: Channel to fetch the message from (defaults to channel it was used in)
<br>

## Setup
```js
await wc.fetchMessage("Message ID")

await wc.fetchMessage("Message ID", Channel)
```