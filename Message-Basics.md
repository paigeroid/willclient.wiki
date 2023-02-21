<div align="center">
	<br />
	<img src="https://github.com/nuttmegg/discord.ps/blob/main/assets/documentation%20logo.png">
</div>

# Run Down
There are various ways to format and send messages
<br><br>

# Sending In Channels
Discord.PS has a similar format for sending as Discord.JS with a few additions and changes
```js
PSClient.channel.send(content);

// or

PSClient.send(content);
```
<br>

# Replying To Messages
```js
PSClient.reply(content);
```
<br>

# Automatically Deleting
Discord.PS has built in auto deleting that can be used<br>
In this example it deletes after 5 seconds
```js
PSClient.channel.send(content, {deleteAfter: "3s"});
```
<br>

# Embeds
Embeds are put into messages using this:
```js
PSClient.channel.send(content, {embeds: [embed]});

// without content

PSClient.channel.send({embeds: [embed]});
```
for multiple embeds you can do this:
```js
PSClient.channel.send(content, {embeds: [embed1, embed2]});

// without content

PSClient.channel.send({embeds: [embed1, embed2]});
```
<br>

# Components
Components like buttons and selections are put into messages using this:
```js
// any of these work
let row = new PSClient.ActionRow([button]);
let row = new PSClient.ActionRow([selection]);
let row = new PSClient.ActionRow([button, selection]);

PSClient.channel.send(content, {components: [row]});

// without content

PSClient.channel.send({components: [row]});
```
<br>

# Getting Message Context
This is already a part of Discord.JS but ported over<br>
To get a message's context after sending it you can do this:
```js
// YOU HAVE TO USE ASYNC TO USE AWAIT

let message = await PSClient.channel.send("a");

console.log(message.content); // "a"
```