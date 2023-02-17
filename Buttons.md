<div align="center">
	<br />
	<img src="https://github.com/nuttmegg/discord.ps/blob/main/assets/documentation%20logo.png">
</div>

# Run Down
Buttons in Discord.PS function similarly to how they do in Discord.JS except with a few adjustments to make things generally easier<br>
For more info on buttons and how they're formatted check out [this](https://discordjs.guide/interactions/buttons.html#building-and-sending-buttons)
<br><br>

# Creating Buttons
Buttons are classes so they are created like this:
```js
let button = new PSClient.Button({/* stuff */});
```
Now we'll go over the new additions of buttons in Discord.PS
<br><br>

# Button Styles
Discord.PS has built in button styles for you to use<br>
the styles are primary, secondary, success, danger, and link
```js
{
	style: "primary"
}
```
<br>

# Button Structures
If you want more info on how buttons function this is the code:
```js
Button = class {
	constructor(obj) {
		obj.type = 2;
		if (obj.id) {
			obj.custom_id = obj.id;
		}
		if (obj.style) {
			obj.style = this.buttonStyle(obj.style);
		}
		
		return obj;
	}
}
```
<br>

# Button Related Functions
### PSClient.Button
- **Description:** Used to create buttons
- **Setup:** new PSClient.Button(Object)
- **Returns:** `Object`
<br>

### PSClient.buttonStyle
- **Description:** turns the style into a number to be used by the buttons
- **Setup:** PSClient.buttonStyle(style)
- **Returns:** `Number`
<br>