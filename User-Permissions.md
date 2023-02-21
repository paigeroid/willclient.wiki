<div align="center">
	<br />
	<img src="https://github.com/nuttmegg/discord.ps/blob/main/assets/documentation%20logo.png">
</div>

# Run Down
Discord.PS has a custom permission system that's simpler to use with aliases for certain permissions
<br><br>

# Permission Cache
Permission cache returns an object with true or false for each permission
```js
PSClient.user.permissions.cache(?user);

// or

PSClient.user.permissionCache(?user);
```
<br>

# Permission List
Permission list returns an array of every permission a user has
```js
PSClient.user.permissions.list(?user);

// or

PSClient.user.permissionList(?user);
```
<br>

# Has Permissions
Has permissions checks if a user has the given permissions<br>
it takes an array and an optional user
```js
PSClient.user.permissions.has(array, ?user)

// or

PSClient.user.hasPermissions(array, ?user);
```
<br>

# Permission List
If you want to learn more about all the current permissions take a visit to the [permissions list](https://github.com/nuttmegg/discord.ps/blob/main/lists/permissionsList.txt)