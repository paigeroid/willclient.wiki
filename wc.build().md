- Description: Runs files from a given folder path
<br>

## Parameters
- path `String`: The path for the folder that it runs through
- ?ignore `Array`: Files that it ignores (automatically ignores index.js files)
- ?action `Function`: Action it does for the file (automatically just runs it)
<br>

## Setup
```js
wc.build("src/commands/folder")

wc.build("src/commands/folder", ["index.js"] )

wc.build("src/commands/folder", ["index.js"], (path, file) => { require(`../../${path}/${file}`); })
```