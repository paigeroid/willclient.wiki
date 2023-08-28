There are various ways to format and send messages
<br><br>

# Sending In Channels
wc has a similar format for sending as Discord.JS with a few additions and changes
```js
wc.channel.send(content);

// or

wc.send(content);
```
<br>

# Replying To Messages
```js
wc.reply(content);
```
<br>

# Automatically Deleting
wc has built in auto deleting that can be used<br>
In this example it deletes after 5 seconds
```js
wc.send(content, {deleteAfter: "3s"});
```
<br>

# Embeds
Embeds are put into messages using this:
```js
wc.send(content, {embeds: [embed]});

// without content

wc.send({embeds: [embed]});
```
for multiple embeds you can do this:
```js
wc.send(content, {embeds: [embed1, embed2]});

// without content

wc.send({embeds: [embed1, embed2]});
```
<br>

# Components
Components like buttons and selections are put into messages using this:
```jsf
// any of these work
let row = new wc.ActionRow([button]);
let row = new wc.ActionRow([selection]);
let row = new wc.ActionRow([button, selection]);

wc.send(content, {components: [row]});

// without content

wc.send({components: [row]});
```
<br>

# Getting Message Context
This is already a part of Discord.JS but ported over<br>
To get a message's context after sending it you can do this:
```js
// YOU HAVE TO USE ASYNC TO USE AWAIT

let message = await wc.send("a");

console.log(message.content); // "a"
```