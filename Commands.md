All the kingdoms commands are accessed from a main command **/kingdoms**\
**Aliases:**
* /kingdomx
* /kingdomsx
* /kingdom
* /k

You can also add your own aliases from Bukkits `commands.yml` found in the main server folder. However you cannot remove any aliases.\
Command names are not translatable due to performance and stability reasons.

You can read about command permissions on the [Permissions](https://github.com/CryptoMorin/KingdomsX/wiki/Permissions) page.\
Command arguments are either in **<>** or **[]**
**Arguments:**
* `<required>` - You **must** to use this argument in the command.
* `[optional]` - This argument **can** be used in the command.

<br>


# Commands


## Players
#### `/k create <name>`
Create a new kingdom with the specified name. Duplicated and blacklisted names depend on the config options. This also can cost money if you're using Vault. Can be changed in `config.yml` -> `economy`
**Options:**
* `<name>` The name of the kingdom. Must follow the naming convention specified in `config.yml` -> `kingdoms-name`

___
#### `/k rename <name>`
Rename your kingdom. Duplicated and blacklisted names depend on the config options. This also can cost money if you're using Vault. Can be changed in `config.yml` -> `economy`
**Options:**
* `<name>` The new name of the kingdom. Must follow the naming convention specified in `config.yml` -> `kingdoms-name`

___
#### `/k lore <description/remove>`
Set your kingdom lore. This lore will display when players come from another land to your land. It might not display the lore depending if you came from the same land type. (Wilderness -> Wilderness, Another Kingdom -> Your Kingdom, etc...)\
You need to have `LORE` kingdom permission to use this command.
**Options:**
* `<description>` The description of the lore. Supports color codes and must follow the rules specified in `config.yml` -> `kingdoms-lore` There also some special keyword such as `remove` to completely remove this lore.

___
### `/k sethome [center/centerAxis/centerDirection]`
Sets your kingdom home at your location. You need to have `SET_HOME` kingdom permission to use this command. Your kingdom home is probably already set after you create your kingdom.
**Options:**
* `[Safe Options]`
  * `centerDirection` Center the player pitch and yaw.
  * `centerAxis` Centers the player xyz block axis.
  * `center` Centers both player xyz block axis and player yaw and pitch (direction).

___
### `/k unsethome`
Removes your kingdom home. You need to have `SET_HOME` kingdom permission to use this command.

___
### `/k nexus [open]`
Changes your kingdom nexus location. You need to have `NEXUS` kingdom permission to use this command.
**Options:**
* `[open]` If you have the permission, you can open your nexus remotely.

___
###
More information coming soon..

___
## Admins
Information coming soon...