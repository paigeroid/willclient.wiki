Buttons function similarly to how they do in Discord.JS except with a few adjustments to make things generally easier<br>
For more info on buttons and how they're formatted check out [this](https://discordjs.guide/interactions/buttons.html#building-and-sending-buttons)
<br><br>

# Creating Buttons
Buttons are classes so they are created like this:
```js
let button = new wc.Button({/* stuff */});
```
Now we'll go over the new additions
<br><br>

# Button Styles
wc has built in button styles for you to use<br>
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