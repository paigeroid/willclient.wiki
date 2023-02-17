<div align="center">
	<br />
	<img src="https://github.com/nuttmegg/discord.ps/blob/main/assets/documentation%20logo.png">
</div>

# Run Down
Selections in Discord.PS function similarly to how they do in Discord.JS except with a few adjustments to make things generally easier<br>
For more info on select menus and how they're formatted check out [this](https://discordjs.guide/interactions/select-menus.html#building-and-sending-select-menus)
<br><br>

# Creating Selections
Selections are classes so they are created like this:
```js
let selection = new PSClient.Selection({/* stuff */});

// or

let selection = new PSClient.SelectMenu({/* stuff */});
```
<br><br>

# Selection Structures
If you want more info on how selections function this is the code:
```js
Selection = class {
	constructor(obj) {
		obj.type = 3;
		if (obj.id) {
			obj.custom_id = obj.id;
		}
		if (obj.label || obj.text) {
			obj.placeholder = (obj.label) ? obj.label : obj.text;
		}
		if (obj.minimum || obj.min) {
			obj.min_values = (obj.minimum) ? obj.minimum : obj.min;
		}
		if (obj.maximum || obj.max) {
			obj.max_values = (obj.maximum) ? obj.maximum : obj.max;
		}

		return obj;
	}
}
```
<br>

# Selection Related Functions
### PSClient.Selection
- **Description:** Used to create selections
- **Setup:** new PSClient.Selection(Object)
- **Aliases:** SelectMenu
- **Returns:** `Object`
<br>