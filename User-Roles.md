<div align="center">
	<br />
	<img src="https://github.com/nuttmegg/discord.ps/blob/main/assets/documentation%20logo.png">
</div>

# Run Down
Discord.PS lets you use a user's roles simpler than Discord.JS
<br><br>

# Role Cache
Role cache returns a user's full role list with all the info
```js
PSClient.user.roles.cache(?user);

// or

PSClient.user.roleCache(?user);
```
<br>

# Role List
Role list returns an array of all role names a user has
```js
PSClient.user.roles.list(?user);

// or

PSClient.user.roleList(?user);
```
<br>

# Role Ids
Role ids returns an array of all role ids a user has
```js
PSClient.user.roles.ids(?user);

// or

PSClient.user.roleIds(?user);
```
<br>

# Has Role
Has role checks if a user has the given roles by id<br>
it takes a role id and an optional user
```js
PSClient.user.roles.has(role id, ?user);

// or

PSClient.user.hasRole(role id, ?user);
```
<br>

# Has Role Name
HasName checks if a user has the given roles by name<br>
it takes a role name and an optional user
```js
PSClient.user.roles.hasName(role name, ?user);

// or

PSClient.user.hasRoleName(role name, ?user);
```