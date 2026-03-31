# Not Frequently Asked Questions

But we're here to answer them anyways.

### Table of Contents
* [Creating custom turrets](#creating-custom-turrets)
* [Making custom misc upgrades](#making-custom-misc-upgrades)
* [Database Issues](#database-issues)
* [EntityRemoveEvent Warning](#entityremoveevent-warning)
* [Possible Malware Detections](#possible-malware-detections)
* [How to disable the nexus?](#how-to-disable-the-nexus)
* [Advanced PvP Settings](#advanced-pvp-settings)
* [How to change build duration for turrets and structures?](#how-to-change-build-duration-for-turrets-and-structures)
* [Private Support & Conversations](#private-support--conversations)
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

### Public Key Retrieval is not allowed

```hs
Caused by: java.sql.SQLNonTransientConnectionException: Public Key Retrieval is not allowed
Caused by: org.kingdoms.libs.mysql.cj.exceptions.UnableToConnectException: Public Key Retrieval is not allowed
```

You simply need to stop your server first, then set [`config.yml` -> `allow-public-key-retrieval`](https://github.com/CryptoMorin/KingdomsX/blob/6233c255858c4d834e697fb9267ea2155ac71605/core/src/main/resources/config.yml#L335-L337) to **true** and restart.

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

### Host is blocked because of many connection errors

```hs
Caused by: java.sql.SQLException: CLI-specific condition,  message from server: "Host '...' is blocked because of many connection errors; unblock with 'mysqladmin flush-hosts'"
```

This means that you had an error in your previous restarts that you didn't pay attention to, now your database has locked down any connection until you fix the issue. What you need to do is to go back in your logs and see when this error started happening. You'll likely find another error message that is slightly different than this message. If you couldn't find the solution to the first error in this FAQ, you can report the logs to the developers.

> [!NOTE]
> After you fixed the error, you need to run `mysqladmin flush-hosts` like the error says.
> Otherwise this error will continue to happen. If you don't have direct SSH access to the
> database server, you can manually run the `FLUSH HOSTS` SQL statement instead.
> Make sure all of this is done when your server is not running.

> [!TIP]
> If you're unable to find the first error, you can also flush hosts which lets you see the actual error
> the next time you restart. However, in rare cases the error might be hidden and require you to directly check
> your database logs for more information (for example, using the `SET GLOBAL log_warnings = 2` SQL statement.)

Number of interrupted connect requests allowed is determined by the value of the `max_connect_errors` system variable. After `max_connect_errors` number of  failed requests, mysqld assumes that something is wrong (for example, that someone is trying to break in), and blocks the host from further connections.

# EntityRemoveEvent Warning

```hs
[Server thread/WARN]: [KingdomsX] "Kingdoms v..." has registered a listener for org.bukkit.event.entity.EntityRemoveEvent on method "private static void org.kingdoms.utils.hash.EntityHashHandler$a.a(org.bukkit.event.entity.EntityRemoveEvent)", but the event is Deprecated. "Server performance will be affected"; please notify the authors [Crypto Morin].
```

This is a misleading message added by Paper in one of their recent v1.21 updates. This error claims that this affects server performance which is wrong and it's simply a generic message for server owners to bother developers for no reason. [This however was fixed in newer Paper versions.](https://github.com/PaperMC/Paper/pull/11961) So you simply have to update your Paper to the latest **v1.21.4** build in order to fix this issue or you could simply ignore it as it doesn't really affect anything.

# Possible Malware Detections

In this section I'll answer some questions about the plugin being detected as possible malware due to the heavy "hacky" code it uses to bypass some limitations. Keep in mind that Minecraft developers were forced to resort to hacky solutions from the start due to how Minecraft's code works.

> [!NOTE]
> As of Kingdoms **v1.17.13-BETA**, the plugin will automatically verify itself using an internal hash without requiring an internet connection.
> This is only useful when a virus is designed to inject files/code into other plugins. However, it's obviously not useful against MITM attacks.
> However this verification currently doesn't work on JARs downloaded from Spigot as Spigot itself injects some code after the JAR is downloaded.
>
> This system has had more than 10 true-positives as of 10/15/2025 with zero false-positives.
> You can read [here](#plugin-integrity-check-failed) to see an example of how it works.

> [!NOTE]
> The plugin is obfuscated merely because of Spigot's file size limit. The standard file size limit for direct uploads to Spigot is 4MB and we had to have several discussions with Spigot's team to increase this file size limit now that our plugin is around 6MB. However, this obfuscation is designed to minimize the size as much as possible, not to make the code harder to read, so most of the plugins code is still readable after being de-obfuscated, except some Kotlin classes that use advanced syntax and are pretty unreadable even without obfuscation.

**Last Update Info:**
* 04/09/2025
* [KingdomsX v1.17.12.1-BETA](https://discord.com/channels/429132410748141579/430983456932102154/1357030242602057748)
* [LuckPerms (Bukkit) v5.4.131](https://www.spigotmc.org/resources/luckperms.28140/download?version=544174)
* [PluginScan v1.0.3](https://scan.rikonardo.com/)
* [ByteScan Discord v1.1.4](https://discord.gg/vMAvuA6k)

### VirusTotal
If you run the plugin through [VirusTotal](https://www.virustotal.com/gui/file/9830aacfd74f140419fe9eaf9738d32c753a063e39582c476f7044cac2551213/), you'll see that the plugin comes back with zero threats.

![Image showing VirusTotal's report summary of Kingdoms](https://github.com/user-attachments/assets/d215b039-e0a9-409b-b12d-64d33f11b791)

### PluginScan & ByteScan
If you use services that are designed with Minecraft plugins in mind, such as [PluginScan](https://scan.rikonardo.com/) and [ByteScan Discord](https://discord.gg/vMAvuA6k) you'll see several threats which are reasonable. The threats shown here are only from PluginScan, however ByteScan will basically show the same threats.

> [!NOTE]
> This section requires you to have advanced knowledge of Minecraft plugins and Java in general. If you don't, you will not understand any of the things mentioned here and you'll need to discuss this with your server developers. If you have any questions, I'll try to answer them.

![Image showing PluginScan's report of Kingdoms](https://github.com/user-attachments/assets/e772611e-c9c4-4c7d-9819-d01229549339)

#### org.kingdoms.utils.internal.ProxyBytecodeManipulator

A class that contains experimental code, some code in that class are never used, but they're all quite "dangerous" in the fact that it may simply break things or its functionality might break in future spigot updates. Right now the only thing it does is injecting custom kingdoms command and loading/unloading addons.

#### org.kingdoms.asm.SafeClassDefiner

This is entirely an experimental class as well, it's not used anywhere in the plugin. It's basically kept for future updates when Forge and Fabric support is added. It basically makes it possible to register custom events to all platforms other than Bukkit.

#### Class Loaders
```hs
in org.kingdoms.dependencies.classpath.IsolatedClassLoader
in org.kingdoms.dependencies.classpath.JarInJarClassLoader
in org.kingdoms.dependencies.classpath.JarInJarClassPathAppender
in org.kingdoms.dependencies.classpath.ReflectionClassPathAppender

in org.kingdoms.libs.asm.ClassReader
in org.kingdoms.libs.asm.Constants
```

These all do one thing. They basically download and load external libraries. This is marked as dangerous because it really is as it basically fiddles with low-level Java mechanics (basically similar to machine code for computers) due to how Minecraft plugins work in general. The library marked here is [ASM](<https://asm.ow2.io/>) it's pretty much industry-standard.

* Why does the plugin download libraries in the first place? Because if the mentioned file size limit libraries cannot be shaded and the fact that the plugin shouldn't be shipped with unnecessary libraries if your server doesn't even use them. For example, if you use H2 database, there is no reason to load MySQL drivers as well.
* What libraries does the plugin download? Mostly utility classes which most of them are open sourced. Such as [XSeries](https://github.com/CryptoMorin/XSeries), [database drivers](https://docs.oracle.com/javase/8/docs/technotes/guides/jdbc) and Java utilities such as [caffeine](https://github.com/ben-manes/caffeine) that help with performance.
* Where are the libraries downloaded from? [Maven](https://central.sonatype.com/). While any malware can easily be uploaded to Maven, the plugin only uses the known libraries which are mostly open source. You can check these downloaded libraries in the `Kingdoms/libs` folder.

If you run the same scan using PluginScan but for **LuckPerms**, you'll receive a similar detection. Kingdoms pretty much uses the same thing for loading libraries as LuckPerms. The reason why it isn't being fully detected is because LuckPerms jar itself is nested. It's basically a .jar in another .jar file and anti-viruses cant property detect these:

![Image showing PluginScan's report of LuckPerms with 2 threats](https://github.com/user-attachments/assets/7af10b83-fe60-4f67-9f2b-61d77d2c57c6) ![Image showing LuckPerms JAR archive content](https://github.com/user-attachments/assets/2906cc22-0735-4eee-ac09-cd2a58c3d2da)

#### Others

![Image showing ByteScan's report](https://github.com/user-attachments/assets/e8f51e50-376d-4e49-a819-a3d0911fda7e)

* **[MODERATE] Possible binary embedded in class file**: This is simply because the class is too complex and its size is unusually big.
* **[MODERATE] Plugin can load new plugins in runtime (CommandUpdates)**: Yes, it can! That's how Kingdoms handles addons with `/k admin addons`
* **[MODERATE] Plugin can set player's op status (ConfigCommand)**: Yes, it can! That's used when you define a `OP:command...` option inside a config and it runs the command as the player as if they were OP and had all permissions.
* **[LOW] Plugin can hide malicious references by using reflection**: This simply goes back to Minecraft limitations. A lot of developers use reflection to bypass limitations and shortcomings of Spigot's API to access great features.
* **[LOW] Multiple listeners found**: I'm not sure how this is even a threat, most plugins have listeners, it's a pretty documented Bukkit API.
* **[LOW] Possible class injection (or just a library)**: They're just utility classes for the plugin.

## Plugin integrity check failed

<img align="right" width="360" height="240" alt="image of hazard sign" src="https://github.com/user-attachments/assets/70109bf8-4652-4274-b980-df1997c0e9a8" />

If you get any messages in your console saying that the plugin failed to load because of `Plugin integrity check failed` that most likely means you have a virus that injected malicious things into Kingdoms JAR! If a developer gave you a link to this location, it means you 100% have a virus.

This usually happens because you downloaded some plugin from an untrusted source (such as cracking websites like BlackSpigot.com, Spigotunlocked.com, etc.)\
When this happens, it means that **all your plugins are infected as well**, so you can't just find the source and delete it, you have to take care of everything.

But do not worry. These viruses are usually easy to fix. You have to follow these steps:

* Stop the server
* Delete **all** the plugins inside the plugins folder.
* Delete the entire `plugins/.paper-remapped` folder (if you have one).
* Re-download kingdoms plugin again and put it inside the plugins folder. (Do not put any other plugins in the server)
* Start the server.

If your server started successfully, that means the virus has only spread to plugin JAR files and you can now re-download all your plugins again and start the server. After starting the server, make sure Kingdoms doesn't fail to start with the same error message.

> [!CAUTION]
> Do not re-use the old plugin JAR files you had, delete all of them. They're all infected.

If your server was hosted by another provider (you didn't self-host it on your computer) you and your server are most likely going to be fine, but if you executed one of the infected JARs on your own computer (by double-clicking it like an `.exe` file) or used it to run a server locally, that could have hidden effects of the virus that can linger in your computer in the background and it's recommended to run an anti-virus to be sure.\
If the issue persists, contact the KingdomsX developers and they will help you further.

> [!WARNING]
> There have been reported cases in which the server JAR itself was infected. This is highly unlikely because usually you're not able to change
> a JAR that's already in use by Java class loaders, unless you were tricked to use custom JVM flags to use Java Agents or Java Instruments.
>
> If you deleted all your plugins and kingdoms still fails to load for the same reason, try deleting your server JAR and
> download it from [trusted sources](https://papermc.io/downloads/paper) or choose it again from your hosting provider's panel.


# How to disable the nexus?

> [!WARNING]
> Disabling the nexus will prevent you from doing the following:
>   * Upgrading misc, champion and powerup upgrades.
>   * Managing your relationship attribute settings.
>   * Changing your ranks and permissions.
>   * Changing other settings like public homes, being pacifist, buying shields, etc.

* You need to disable the [/k nexus](https://github.com/CryptoMorin/KingdomsX/wiki/Commands#k-nexus) command. See [this FAQ](https://github.com/CryptoMorin/KingdomsX/wiki/FAQ#how-to-disable-a-command) for disabling commands. 
* You should disable placing the nexus on `/k create` in [config.yml](https://github.com/CryptoMorin/KingdomsX/blob/c4b0475b0dc10c573690d230ab9899691d02062b/core/src/main/resources/config.yml#L1446-L1447)

> [!TIP]
> If you simply do not like the building itself, you can still
> leave [/k nexus open](https://github.com/CryptoMorin/KingdomsX/wiki/Commands#k-nexus) and give players permission to use that command (they can't use it by default) however this won't
> let them upgrade the kingdom itself as it requires a nexus to be placed.

# Advanced PvP Settings

Currently the plugin offers a wide range of [predefined PvP modes](https://github.com/CryptoMorin/KingdomsX/blob/c8f86497aceb250fdf5b23feff07c088aa3561fc/core/src/main/resources/relations.yml#L26-L40) that you can select which controls who can hit who.\
If none of these settings match your requirements, you'd have to get a little more creative by using [placeholders](https://github.com/CryptoMorin/KingdomsX/wiki/Placeholders) and [conditions](https://github.com/CryptoMorin/KingdomsX/wiki/Config#conditions) on the [`pvp-advanced` option in `relations.yml`](https://github.com/CryptoMorin/KingdomsX/blob/c8f86497aceb250fdf5b23feff07c088aa3561fc/core/src/main/resources/relations.yml#L42-L54).

> [!NOTE]
> In the two examples below, we'll focus on applying special rules to [pacifist kingdoms](https://github.com/CryptoMorin/KingdomsX/wiki/Introduction#pacifism--shields). Make sure that [PvP is disabled for pacifists (should be: `disable-pvp: true`)](https://github.com/CryptoMorin/KingdomsX/blob/c8f86497aceb250fdf5b23feff07c088aa3561fc/core/src/main/resources/invasions.yml#L255-L256) because otherwise the examples below won't work properly.\
Also make sure MassWar is not running, as you might've configured [special PvP settings for MassWar](https://github.com/CryptoMorin/KingdomsX/blob/c8f86497aceb250fdf5b23feff07c088aa3561fc/core/src/main/resources/invasions.yml#L352-L360).

### Applying territory pvp rules for pacifists only

Let's say you want pacifist kingdoms to be able to PvP as long as they're both in unclaimed lands (wilderness), but everyone else who aren't part of a pacifist kingdom should have normal PvP rules based on their relationship everywhere.

To make that work, we can use:
* ```yml
  pvp: territory
  ```
* ```yml
  pvp-advanced: '!(!can_fight && (kingdoms_kingdom_is_pacifist || {other*kingdoms_kingdom_is_pacifist})) || !ceasefire'
  ```

This will prevent players from attacking each other if either of them is in their own land and is a pacifist. Other players that are not pacifists will have PvP enabled everywhere unless they're allied/members

**Breakdown:**
  * `!(!can_fight && (kingdoms_kingdom_is_pacifist || {other*kingdoms_kingdom_is_pacifist}))`
    * `!can_fight`: If they can't fight (based on the **territory** rule)
    * **and**
    * `(kingdoms_kingdom_is_pacifist || {other*kingdoms_kingdom_is_pacifist})`: Either kingdom is pacifist.
  * **or**
  * `!ceasefire`: Don't allow players to fight if they have some kind of ceasefire relationship attribute.

### Enable PvP for pacifist players when they're in someone else's territory

In our previous example, pacifists were protected when they're inside their own land, however let's make it so that they're protected everywhere even in wilderness except when they're in an enemy's land:
* ```yml
  pvp: normal
  ```
* ```yml
  pvp-advanced: 'can_fight || ((kingdoms_kingdom_is_pacifist && kingdoms_land_relation == 'ENEMY') || ({other*kingdoms_kingdom_is_pacifist} && {other*kingdoms_land_relation} == 'ENEMY'))'
  ```

> [!IMPORTANT]
> Make sure to restart to apply the changes.

# How to change build duration for turrets and structures?

Turrets and structures use a shared set of settings in [declarations/building.yml](https://github.com/CryptoMorin/KingdomsX/blob/7b69207d4622e1981565d13b9430889b96603cf8/core/src/main/resources/declarations/building.yml#L17-L23) for the build duration.\
As you can see, each type of building has its own duration, and these duration use [math equations](https://github.com/CryptoMorin/KingdomsX/wiki/Config#math).

* **Opening:** When the building is placed for the first time. This is also used when you remove a certain building and place it again.
* **Upgrading:** Obviously when the building is upgraded.
* **Repairing:** When the building has hit 0 durability and needs a full repair.
* **Demolishing:** Used for breaking the building. Usually a low build duration is preferred for this.

As you can see the default options use complicated math equations. Specially the `<build-duration-factor>` variable which is from [YAML modules](https://github.com/CryptoMorin/KingdomsX/wiki/YAML#yaml-modules).\
This variable is used as a factor to avoid repeating the same settings in each structure and turret. You can see examples in [Turrets/arrow.yml](https://github.com/CryptoMorin/KingdomsX/blob/7b69207d4622e1981565d13b9430889b96603cf8/core/src/main/resources/Turrets/arrow.yml#L5) and [Structures/nexus.yml](https://github.com/CryptoMorin/KingdomsX/blob/7b69207d4622e1981565d13b9430889b96603cf8/core/src/main/resources/Structures/nexus.yml#L8).

If you can get what you want by modifying the `<build-duration-factor>` variable, that'd make things a lot faster, otherwise if you need specific math equations or values for a specific turret/structure, then you need to take advantage of [YAML module override feature](https://github.com/CryptoMorin/KingdomsX/wiki/YAML#yaml-modules).

Let's say you want to make it so that placing a nexus at any level takes no time at all. You can't just set `<build-duration-factor>` to a really negative duration since the `upgrading` build duration also depends on that variable. Instead, you have to copy the build duration settings from `declarations/building.yml` to `Structures/nexus.yml`:

```yml
build-duration:
  opening: 0
```

Let's say you wanted to make it so that upgrading the arrow turret needs 24hrs for every level. You have to put this in `Turrets/arrow.yml`:

```yml
build-duration:
  upgrading: 'level * [24hrs]'
```

> [!NOTE]
> Obviously these settings do not apply to buildings that are already in the process of being changed.
> You'd have to either restart the server or cancel the building construction to update the duration.

# Private Support & Conversations

You can't have private conversations with any of the moderation team on the Discord server. Here is a list of common things people would like to have private conversations about and what they should do instead:

* **I want the source code** -> [About the source code on FAQ](https://github.com/CryptoMorin/KingdomsX/wiki/FAQ#source-code).
* **Do you accept commissions?** -> No all new features must go through the process of [feature cycles](https://github.com/CryptoMorin/KingdomsX/wiki/Features#feature-cycles) and must be suggested in the Discord's [#suggestions](https://discord.com/channels/429132410748141579/996396983633858560) channel or [GitHub Issues](https://github.com/CryptoMorin/KingdomsX/issues) (Discord is preferred as GitHub is rarely used for these things.)
* **Will you accept any of the above for a certain amount of money?** -> No.
* **I want to report an exploit/security issue.** -> Ask in the general chat for the moderation team to open a ticket for you (mention that it's for an exploit)
* **I just want to ask questions related to the plugin privately!** -> Sure, you can have private support for normal questions that are related to the plugin. Ask for a ticket to be opened (mention that it's just related to simple questions about the plugin.)

If what you want isn't listed here that probably means you need to ask it in the general support chat.