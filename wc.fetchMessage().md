- Description: Fetches a message by ID and channel
<br>

## Parameters
- ID `String`: Message ID to fetch
- ?Channel `Channel`: Channel to fetch the message from (defaults to channel it was used in)
<br>

## Setup
```js
wc.fetchMessage("Message ID")

wc.fetchMessage("Message ID", Channel)
```