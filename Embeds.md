Embeds function similarly to how they do in Discord.JS except with a few adjustments to make things generally easier<br>
For more info on embeds and how they're formatted check out [this](https://discordjs.guide/popular-topics/embeds.html#embed-preview)
<br><br>

# Creating Embeds
Embeds are classes so they are created like this:
```js
let embed = new wc.Embed({/* stuff */});
```
Now we'll go over the new additions for embeds
<br><br>

# Embed Colors
wc has built in colors that you can use for embeds<br>
If you want a full list of the colors you can look [here](https://github.com/paigeroid/willclient/blob/main/lists/colorList.txt)<br><br>

For this example let's say we want to make the embed color blurple
```js
{
	// it can be any of these
	color: wc.colors.blurple
	color: "#7289da"
	color: 0x7289da
}
```
<br>

# Embed Timestamps
wc also has built in times that you can use for embeds<br>
You can either just make the timestamp value "now" or "current" or alternatively you can use wc.time and they should function the same.
```js
{
	// it can be any of these
	timestamp: "now"
	timestamp: "current"
	timestamp: wc.time.now.embed
	timestamp: wc.time.set.embed(date)
}
```
<br>

# Embed Structures
If you want more info on how embeds function this is the code:
```js
Embed = class {
	constructor(obj) {
		if (obj.color) { obj.color = obj.color.colorFormat(); }
		if (obj.author) {
			if (obj.author.icon) { obj.author.icon_url = obj.author.icon; }
			else if (obj.author.iconURL) { obj.author.icon_url = obj.author.iconURL; }
		}
		if (typeof obj.thumbnail == "string") {
			let thumbnail = obj.thumbnail;
			obj.thumbnail = { url: thumbnail };
		}
		if (obj.fields) {
			let fixFields = [];
			
			obj.fields.forEach( (field) => {
				fixFields.push(field);
				if (field.newline) { fixFields.push({ name:"** **", value: "** **", inline: false}); }
			});

			obj.fields = fixFields;
		}
		if (typeof obj.image == "string") {
			let image = obj.image;
			obj.image = { url: image };
		}
		if (obj.timestamp) {
			if (obj.timestamp.toLowerCase() == "current" || obj.timestamp.toLowerCase() == "now") obj.timestamp = new Date().toISOString();
		}
		if (obj.footer) {
			if (typeof obj.footer == "string") {
				let footer = obj.footer;
				obj.footer = { text: footer };
			}
			
			if (obj.footer.name) { obj.footer.text = obj.footer.name; }
			if (obj.footer.icon) { obj.footer.icon_url = obj.footer.icon; }
			else if (obj.footer.iconURL) { obj.footer.icon_url = obj.footer.iconURL; }
		}
		
		return obj;
	}
}
```