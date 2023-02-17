<div align="center">
	<br />
	<img src="https://github.com/nuttmegg/discord.ps/blob/main/assets/documentation%20logo.png">
</div>

# Run Down
Discord.PS has built in unix and embed times that you can use in messages to show things like relative times as well as others<br>
For more info on message timestamps you can look [here](https://gist.github.com/LeviSnoot/d9147767abeef2f770e9ddcd91eb85aa)
<br><br>

# Time Types
There are two types of times those being:
- Now
- Set
<br><br>

# Now
Now is a class called with PSClient.time.now and it represents the current time<br>
This is the code if you want to look through it:
```js
now = new class {
	get embed() { return new Date().toISOString(); }
	get default() { return `<t:${Math.round(new Date().getTime() / 1000)}>` }
	get shortTime() { return `<t:${Math.round(new Date().getTime() / 1000)}:t>` }
	get longTime() { return `<t:${Math.round(new Date().getTime() / 1000)}:T>` }
	get shortDate() { return `<t:${Math.round(new Date().getTime() / 1000)}:d>` }
	get longDate() { return `<t:${Math.round(new Date().getTime() / 1000)}:D>` }
	get shortDT() { return `<t:${Math.round(new Date().getTime() / 1000)}:f>` }
	get longDT() { return `<t:${Math.round(new Date().getTime() / 1000)}:F>` }
	get relative() { return `<t:${Math.round(new Date().getTime() / 1000)}:R>` }
}
```
<br>

# Set
Set is a class called with PSClient.time.set and it represents a set (given) time<br>
This is the code if you want to look through it:
```js
set = new class {
	embed(date) { return new Date(date).toISOString(); }
	default(date) { return `<t:${Math.round(new Date(date).getTime() / 1000)}>` }
	shortTime(date) { return `<t:${Math.round(new Date(date).getTime() / 1000)}:t>` }
	longTime(date) { return `<t:${Math.round(new Date(date).getTime() / 1000)}:T>` }
	shortDate(date) { return `<t:${Math.round(new Date(date).getTime() / 1000)}:d>` }
	longDate(date) { return `<t:${Math.round(new Date(date).getTime() / 1000)}:D>` }
	shortDT(date) { return `<t:${Math.round(new Date(date).getTime() / 1000)}:f>` }
	longDT(date) { return `<t:${Math.round(new Date(date).getTime() / 1000)}:F>` }
	relative(date) { return `<t:${Math.round(new Date(date).getTime() / 1000)}:R>` }
}
```
<br>


# Message Times
Let's say we want to make a message say the relative time from when the message was sent to now, we can do that with this:
```js
{
    timestamp: PSClient.time.now.relative
}
```
Alternatively let's say we want to make a message that says the relative time from from a set date like 11/28/2018 to now, we can do that with this:
```js
{
    timestamp: PSClient.time.set.relative("11/28/2018");
}
```
<br>

# Embed Times
Let's say we want to make an embed's timestamp the current time, we can do that with this:
```js
{
    timestamp: PSClient.time.now.embed
}
```
Alternatively let's say we want to make an embed's timestamp a set date like 11/28/2018, we can also do that with this:
```js
{
    timestamp: PSClient.time.set.embed("11/28/2018")
}
```