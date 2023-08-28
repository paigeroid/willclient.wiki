- Description: Fetches what a message is replying to
<br>

## Parameters
- ?Message `Message`: Message to get the reply from (defaults to the message it was used in)
<br>

## Setup
```js
await wc.fetchReply()

await wc.fetchReply(Message)
```