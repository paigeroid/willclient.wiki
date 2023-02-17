<div align="center">
	<br />
	<img src="https://github.com/nuttmegg/discord.ps/blob/main/assets/documentation%20logo.png">
</div>

# Run Down
Action rows are what puts buttons and selections together on one row<br>
you can have up to 5 action rows per message
<br><br>

# Creating Action Rows
Action rows are classes so they are created like this:
```js
let row = new PSClient.ActionRow([/* stuff */]);
```
<br>

# Action Row Structures
If you want more info on how action rows function this is the code:
```js
ActionRow = class {
	constructor(array) {
		return { type: 1, components: array };
	}
}
```
<br>

# Action Row Related Functions
### PSClient.ActionRow
- **Description:** Used to create action rows
- **Setup:** new PSClient.ActionRow(Array)
- **Aliases:** Row
- **Returns:** `Object`
<br>