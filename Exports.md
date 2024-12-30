# Exports
A complete list of available export(s)

## Shared
Export(s) available on for use on the client & server

### `GetPlayerData()`
Retrieves player data. Optionally, you can pass a string to get a specific piece of data.

### Syntax
**Client:**
```lua
exports.lation_mining:GetPlayerData([key])
```
* `key` (optional, string): The specific player data field you want to retrieve (e.g., `"level"`, `"exp"`, `"mined"`). If omitted, returns a table with all player data.

**Server:**
```lua
exports.lation_mining:GetPlayerData(source, [key])
```
* `source` (required, number): The player's source
* `key` (optional, string): The specific player data field you want to retrieve (e.g., `"level"`, `"exp"`, `"mined"`). If omitted, returns a table with all player data.

### Returns
* If key is provided: Returns the value of the specified data field.
* If key is not provided: Returns a table containing all player data fields.

### Example
**Client:** Retrieve all player data
```lua
local data = exports.lation_mining:GetPlayerData()
if not data then return end

print('Player\'s identifier: ', data.identifier)
print('Player\'s name: ', data.name)
print('Player\'s level: ', data.level)
print('Player\'s XP: ', data.exp)
print('Player\'s total mined ores: ', data.mined)
print('Player\'s total smelted ingots: ', data.smelted)
print('Player\'s total money earned: ', data.earned)
```
**Client:** Retrieve a specific piece of player data
```lua
local level = exports.lation_mining:GetPlayerData('level')
if not level then return end

print('Player\'s level: ', level)
```
**Server:** Retrieve all player data
```lua
local source = 1 -- Replace with player's source
local data = exports.lation_mining:GetPlayerData(source)
if not data then return end

print('Player\'s identifier: ', data.identifier)
print('Player\'s name: ', data.name)
print('Player\'s level: ', data.level)
print('Player\'s XP: ', data.exp)
print('Player\'s total mined ores: ', data.mined)
print('Player\'s total smelted ingots: ', data.smelted)
print('Player\'s total money earned: ', data.earned)
```
**Server:** Retrieve a specific piece of player data
```lua
local source = 1 -- Replace with player's source
local level = exports.lation_mining:GetPlayerData(source, 'level')
if not level then return end

print('Player\'s level: ', level)
```

## Server
Export(s) available on for use on the server

### `AddPlayerData()`
Adds an amount to a player's specified data field.

### Syntax
```lua
exports.lation_mining:AddPlayerData(source, dataType, amount)
```
* `source` (required, number): The player's source
* `dataType` (required, string): The data field to modify (e.g., `"exp"`, `"mined"`, `"smelted"`)
* `amount` (required, number): The amount to add to the specified data field

### Example
Add XP to a player:
```lua
local source = 1 -- Replace with player's source
exports.lation_mining:AddPlayerData(source, 'exp', 100)
print('Added 100 XP to player!')
```
Add total mined ores to a player:
```lua
local source = 1 -- Replace with player's source
exports.lation_mining:AddPlayerData(source, 'mined', 5)
print('Added 5 mined ores to player\'s total mined ores!')
