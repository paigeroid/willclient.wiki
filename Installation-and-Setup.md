<div align="center">
	<br />
	<img height=200 src="https://github.com/paigeroid/willclient/blob/main/assets/wc-docs.png">
</div>

## Installation
```console
npm i willclient
```
```console
npm i paigeroid/willclient
```

<br>

# Setting Up
## **Discord.JS Client**
Discord+PS is built off of Discord.JS so for it to work you need Discord.JS.
```js
const { Client } = require('discord.js');
const client = new Client({
	// your stuff here
});
```
## **Discord+PS Client**
once you have your Discord.JS client you can add in Discord+PS.<br>
*(prefix is optional)*
```js
const { PSClient } = require('discordpps');
const psc = new PSClient({
	client: client,
	prefix: "!" 
});
```
once you have your ps client set up and working you can run it using these:
```js
client.login(token); // normal discord.js

psc.run(token); // optional alternative
```
