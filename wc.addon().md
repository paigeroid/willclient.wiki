- Description: Similar to compile but usually runs after things are exported out in multi-file setups. <br>
Look to the [Starter Kit](https://github.com/paigeroid/paiges-wc-kit) for more info on multi-file setups.
<br>

## Parameters
- call `String`: Name used to reference the addon
- path `String`: The path for the folder that it adds
- ?ignore `Array`: Files that it ignores
- ?action `Function`: Action it does for the file (automatically just runs it)
<br>

## Setup
```js
wc.addon("folder", "src/plugins/folder")

wc.addon("folder", "src/plugins/folder", ["index.js"] )
```