# Not Frequently Asked Questions

But we're here to answer them anyways.

### Table of Contents
* [Creating custom turrets](#creating-custom-turrets)
* [Making custom misc upgrades](#making-custom-misc-upgrades)
* [Database Issues](#database-issues)
* [Version History](#version-history)

___

# Creating custom turrets
Kingdoms comes with several powerful turrets by default, but also allows server owners to create their own custom ones. All the turret configuration files are located in the `Turrets` folder.

**The basic workflow for creating a new turret is as follows:**
1. Begin by creating a new YML file for your turret in the `Turrets` folder.
2. Copy the configuration of one of the existing turrets (from `arrow.yml` for example) and paste it into your new one.
3. Modify the settings to make your new turret unique.
4. Make your turret available for purchase in the Nexus by adding it to the GUI in `guis` -> `<lang>` -> `structures` -> `nexus` -> `turrets.yml`. Simply copy one of the purchase buttons for other turrets and use it for your new one. Make sure that the button is named the same as in step 1 (without the .yml part; see example for [arrow](https://github.com/CryptoMorin/KingdomsX/blob/250e64c359d580e76916aad3a5482c27e8ad7470/core/src/main/resources/guis/en/structures/nexus/turrets.yml#L6) turret), and don't forget to change the `posx` and `posy` so it doesn't overlap existing items.
5. In `guis` -> `<lang>` -> `turrets` create a new YML file that is named exactly the same as in step 1. This will be the GUI shown when you right-click the turret after it's been placed, containing upgrade, ammo and buttons for other options.
6. Copy one of the guis of existing turret (eg. `arrow.yml`) and paste it into your new file. Configure it to your liking.

> [!NOTE]
> Please refer to [this](https://github.com/CryptoMorin/KingdomsX/wiki/Mechanics#making-custom-turrets) section for a more detailed explanation and an example custom turret that you can use for your server.

# Making custom misc upgrades

We're going to be making a custom misc upgrade that adds permission for players. Thankfully [LuckPerms Contextual Permissions](https://luckperms.net/wiki/Context) make this easier.

1. In [misc-upgrades.yml](https://github.com/CryptoMorin/KingdomsX/blob/master/core/src/main/resources/misc-upgrades.yml) we're going to add a new entry.

```yml
custom-misc-upgrade: # The name here will be important later for permissions and GUIs
  enabled: true
  can-be-disabled: true
  max-level: 3
```

2. Make a new permission group using [/lp creategroup kingdoms](https://luckperms.net/wiki/General-Commands#lp-creategroup-name-weight-displayname). This is where all kingdom related permissions will be defined. It's mostly for organization purposes.

3. We need to install [ExtraContexts](https://github.com/LuckPerms/ExtraContexts) official LuckPerms addon to work with [PlaceholderAPI](https://github.com/CryptoMorin/KingdomsX/wiki/Placeholders)-oriented contexts.

4. Enable placeholder API support in [ExtraContexts config.yml](https://github.com/LuckPerms/ExtraContexts/blob/f554d7170ff9c94bf0d12fa64713f4071f0d0437/src/main/resources/config.yml#L45-L47) and add the a new placeholder for the misc upgrade:
```yml
placeholderapi: true
placeholderapi-placeholders:
  allowflight: "%player_allow_flight%"
  customMiscUpgrade: "%kingdoms_kingdom_upgrade:level type=misc, of=CUSTOM_MISC_UPGRADE%"
```

Here we used a complicated [functional placeholder](https://github.com/CryptoMorin/KingdomsX/wiki/Placeholders#placeholder-functions). The `of` option is determined by the config entry name. We used `custom-misc-upgrade`. A rule of thumb is that whatever name you used, make all the characters uppercase and replace `-` with `_`.

5. Add contextual permissions:
* `/lp group kingdoms permission set kingdoms.misc.custom.1 true customMiscUpgrade=1`
* `/lp group kingdoms permission set kingdoms.misc.custom.2 true customMiscUpgrade=2`
* `/lp group kingdoms permission set kingdoms.misc.custom.3 true customMiscUpgrade=3`

![image](https://github.com/CryptoMorin/KingdomsX/assets/25098093/fc5a4903-6149-4769-819a-1e712914ba6d)

Here we chose `kingdoms.misc.custom.x`, but really, it could be any permission! `customMiscUpgrade` is the context which relies on a single integer.\
We only added 3 of them, because the max level is 3. If you want more levels, go back to step 1 and change the `max-level` option.

6. Make the default group inherit our newly created group: `/lp group default parent add kingdoms`\
This will allow all permissions to automatically use this group no matter what. Now, you might be asking, doesn't this give them the permissions right away whether they have the upgrade or not, or even in a kingdom at all? No, it doesn't because we used contextual permissions which is basically a way of saying "you only have this permission if a certain condition is met" and those conditions being our contexts, i.e. `customMiscUpgrade=x`

If your higher groups (donator ranks, mod, admin, etc) don't inherit the `default` group for some reasons, you also have to add them to these groups too.

![image](https://github.com/CryptoMorin/KingdomsX/assets/25098093/7986f745-e140-4f37-ba4c-4a81b90585bb)

7. Finally we can verify that it works: `/lp user <player> permission check kingdoms.misc.custom.1`

We can also check what's the current context of the player using `/lp user <player> info`

Note that contextual permissions are not that perfect. If you for whatever reason needed to check these permission for a player that's offline, it won't work correctly due to performance issues from LuckPerms side.

8. Add it to the GUI so players can actually upgrade it.
Just adding it to the `misc-upgrade.yml` is not enough, we need to manually open a slot for it inside [misc-upgrades.yml GUI](https://github.com/CryptoMorin/KingdomsX/blob/master/core/src/main/resources/guis/structures/nexus/misc-upgrades.yml)

The GUI's layout is designed to look nice with the default amount of upgrades. So if you want to add it, you should reposition all options.
```yml
options:
 custom-misc-upgrade: # We just reused the same name as it is
   name: "&2My Custom Misc Upgrade"
   material: DIAMOND_BLOCK
   lore: |
     &7Gives you cool permissions
   posx: x
   posy: y
```

Also to translate the name shown in chat for `%upgrade%` placeholder, you can add it to your language file `upgrades -> misc -> custom-misc-upgrade -> name`

**9. Bonus Step:** Upgrade Trees & Commands

You can make another upgrade to be only enabled if a certain condition is met, this works for all upgrades as well. Let's say we only want someone to upgrade this permission if they upgraded `max members` to the maximum level and they have at least 10 members.

```yml
custom-misc-upgrade:
  enabled: true
  can-be-disabled: true
  max-level: 3
  condition:
    "{kingdoms_kingdom_upgrade:level type=misc, of=MAX_MEMBERS} < 10": "miscupgrades.required.max-members"
    "kingdoms_members < 10": "miscupgrades.required.members"
```

Here the keys are conditions and the values are paths to the entry to the error message to send to that player and prevent them from upgrading it if that condition is met. These entries are not defined by default and it can be any entry. You have to add them to your language files like en.yml

# Database Issues

### Outdated MySQL

```hs
java.lang.RuntimeException: java.sql.BatchUpdateException: You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'JSON NULL,`claims` JSON NULL,`protectedBlocks` JSON NULL,`mutedChannels` JSON NU' at line 1
Caused by: java.sql.BatchUpdateException: You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'JSON NULL,`claims` JSON NULL,`protectedBlocks` JSON NULL,`mutedChannels` JSON NU' at line 1
Caused by: java.sql.SQLSyntaxErrorException: You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'JSON NULL,`claims` JSON NULL,`protectedBlocks` JSON NULL,`mutedChannels` JSON NU' at line 1
        at org.kingdoms.libs.mysql.cj.jdbc.exceptions.SQLError.createSQLException(SQLError.java:120) ~[KingdomsX-1.16.19.jar:?]
        at org.kingdoms.libs.mysql.cj.jdbc.exceptions.SQLExceptionsMapping.translateException(SQLExceptionsMapping.java:122) ~[KingdomsX-1.16.19.jar:?]
        at org.kingdoms.libs.mysql.cj.jdbc.StatementImpl.executeInternal(StatementImpl.java:763) ~[KingdomsX-1.16.19.jar:?]
        at org.kingdoms.libs.mysql.cj.jdbc.StatementImpl.execute(StatementImpl.java:780) ~[KingdomsX-1.16.19.jar:?]
        at org.kingdoms.libs.mysql.cj.jdbc.StatementImpl.executeBatchUsingMultiQueries(StatementImpl.java:1019) ~[KingdomsX-1.16.19.jar:?]
        at org.kingdoms.libs.mysql.cj.jdbc.StatementImpl.executeBatchInternal(StatementImpl.java:839) ~[KingdomsX-1.16.19.jar:?]
        at org.kingdoms.libs.mysql.cj.jdbc.StatementImpl.executeBatch(StatementImpl.java:795) ~[KingdomsX-1.16.19.jar:?]        at org.kingdoms.libs.hikari.pool.ProxyStatement.executeBatch(ProxyStatement.java:127) ~[KingdomsX-1.16.19.jar:?]        at org.kingdoms.libs.hikari.pool.HikariProxyStatement.executeBatch(HikariProxyStatement.java) ~[KingdomsX-1.16.19.jar:?]
        at org.kingdoms.data.database.sql.SQLDatabase.<init>(SQLDatabase.java:60) ~[KingdomsX-1.16.19.jar:?]
        ... 16 more
```

This simply means that your MySQL server is outdated and needs to be updated. If your host provides a panel, you can update your MySQL from there, if not, you can manually download and install from the [official MySQL download page](https://dev.mysql.com/downloads/mysql/).

### SSL

```hs
Caused by: org.kingdoms.libs.mysql.cj.jdbc.exceptions.CommunicationsException: Communications link failure
Caused by: javax.net.ssl.SSLHandshakeException: java.security.cert.CertPathValidatorException: Path does not chain with any of the trust anchors
Caused by: java.security.cert.CertificateException: java.security.cert.CertPathValidatorException: Path does not chain with any of the trust anchors
Caused by: java.security.cert.CertPathValidatorException: Path does not chain with any of the trust anchors

// or

Caused by: java.sql.SQLNonTransientConnectionException: SSL Connection required, but not provided by server.
Caused by: org.kingdoms.libs.mysql.cj.exceptions.UnableToConnectException: SSL Connection required, but not provided by server.
```

You simply need to set [ssl](https://github.com/CryptoMorin/KingdomsX/blob/ea04792129a5165909bc5ea657eb447b63dda2f0/core/src/main/resources/config.yml#L307-L308) option to `false` and restart the server.

### maxLifeTime vs wait_timeout

```hs
[org.kingdoms.libs.hikari.pool.PoolBase] kingdoms-hikari - Failed to validate connection org.kingdoms.libs.mysql.cj.jdbc.ConnectionImpl@... (No operations allowed after connection closed.). Possibly consider using a shorter maxLifetime value.
```

This can occur because of several reasons:
* Your [`maximum-lifetime` option in config.yml](https://github.com/CryptoMorin/KingdomsX/blob/5d6af30cedfadac58c2246b9412438d1f7252d50/core/src/main/resources/config.yml#L309-L314) is higher than your [`wait_timout` option in MySQL/MariaDB](https://dev.mysql.com/doc/refman/8.4/en/server-system-variables.html#sysvar_wait_timeout). The solution would be to simply either decrease `maximum-lifetime` or increase `wait_timeout`.
* There's a firewall between your Minecraft server and the MySQL server that terminates MySQL connections itself. Obviously the fix would be to check your firewall settings.
* Can be caused by **SQL Proxies** or **HAProxy**. You should check their timeouts and max connection settings as well.
* There's a chance that this might happen because you're running your server in a VM.
* This can also happen when a low `net.core.somaxconn` kernal parameter is set for your system.

# EntityRemoveEvent Warning

```hs
[Server thread/WARN]: [KingdomsX] "Kingdoms v..." has registered a listener for org.bukkit.event.entity.EntityRemoveEvent on method "private static void org.kingdoms.utils.hash.EntityHashHandler$a.a(org.bukkit.event.entity.EntityRemoveEvent)", but the event is Deprecated. "Server performance will be affected"; please notify the authors [Crypto Morin].
```

This is a misleading message added by Paper in one of their recent v1.21 updates. This error claims that this affects server performance which is wrong and it's simply a generic message for server owners to bother developers for no reason. [This however was fixed in newer Paper versions.](https://github.com/PaperMC/Paper/pull/11961) So you simply have to update your Paper to the latest **v1.21.4** build in order to fix this issue or you could simply ignore it as it doesn't really affect anything.

# Version History

This is for archive purposes only.

**Minecraft Version** | **Latest Plugin Version**
:---: | :---:
**1.20.1** | 1.16.14.1.1
**1.20.2** | 1.16.18
**1.20.4** | 1.16.18