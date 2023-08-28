- Description: Creates a new button listener.
<br>

## Parts
- ctx `Event`: Context of the button event
<br>

## Parameters
- Action `Function`: What it does when a button is pressed 
<br>

## Setup
```js
wc.buttonAction( async (ctx) => {
    // action
})
```
<br>

## Example
```js
wc.buttonAction( async (ctx) => {
    if (ctx.customId == "accept") {
        ctx.reply("Accepted!")
    }
});
```